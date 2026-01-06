# Security & Multi-Tenancy

[Back: Integrations](04-integrations.md) | [Index](00-index.md) | [Next: NFR](06-nfr.md)

---

## Security Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Security Layers                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     Edge Security                        │   │
│  │  CloudFront + WAF + Rate Limiting + DDoS Protection     │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Network Security                       │   │
│  │  VPC + Private Subnets + Security Groups + NACLs        │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 Application Security                     │   │
│  │  JWT Auth + RBAC + Input Validation + CORS              │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Data Security                         │   │
│  │  RLS + Encryption (AES-256) + Secrets Manager           │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Authentication

### JWT Token Authentication

**Token Structure:**

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-uuid",
    "org_id": "org-uuid",
    "role": "warehouse_manager",
    "warehouse_ids": ["wh-uuid-1", "wh-uuid-2"],
    "permissions": ["reservation:read", "reservation:write"],
    "iat": 1700000000,
    "exp": 1700003600
  }
}
```

**Token Lifecycle:**
| Token Type | Expiry | Storage |
|------------|--------|---------|
| Access Token | 1 hour | Memory |
| Refresh Token | 7 days | HttpOnly Cookie |
| Session ID | 24 hours | Redis |

### Password Security

```typescript
// Password requirements
const passwordPolicy = {
  minLength: 8,
  maxLength: 128,
  requireUppercase: true,
  requireLowercase: true,
  requireNumber: true,
  requireSpecial: false,
  preventCommon: true,
  preventReuse: 5, // Last 5 passwords
};

// Hashing
const hashRounds = 12; // bcrypt
```

### Two-Factor Authentication (2FA)

**Supported Methods:**
| Method | Implementation |
|--------|----------------|
| TOTP | Google Authenticator, Authy |
| SMS | Twilio (backup only) |
| Email | Magic link |

### Account Lockout

```typescript
const lockoutPolicy = {
  maxAttempts: 5,
  lockoutDuration: 15 * 60, // 15 minutes
  progressiveDelay: true, // Exponential backoff
  notifyUser: true, // Email on lockout
};
```

---

## Authorization (RBAC)

### Role Hierarchy

```
super_admin
    └── org_admin
            ├── warehouse_manager
            │       └── warehouse_staff
            ├── transport_admin
            │       └── driver
            └── shipper
```

### Permissions Matrix

| Permission          | Super Admin | Org Admin | WH Manager | Staff | Transport Admin | Driver | Shipper |
| ------------------- | :---------: | :-------: | :--------: | :---: | :-------------: | :----: | :-----: |
| **Organizations**   |
| org:create          |      ✓      |     -     |     -      |   -   |        -        |   -    |    -    |
| org:read:all        |      ✓      |     -     |     -      |   -   |        -        |   -    |    -    |
| org:read:own        |      ✓      |     ✓     |     -      |   -   |        -        |   -    |    -    |
| org:update:own      |      ✓      |     ✓     |     -      |   -   |        -        |   -    |    -    |
| **Warehouses**      |
| warehouse:create    |      ✓      |     ✓     |     -      |   -   |        -        |   -    |    -    |
| warehouse:read      |      ✓      |     ✓     |    ✓\*     |  ✓\*  |        P        |   -    |    -    |
| warehouse:update    |      ✓      |     ✓     |    ✓\*     |   -   |        -        |   -    |    -    |
| **Reservations**    |
| reservation:create  |      ✓      |     ✓     |     ✓      |   -   |        ✓        |   ✓    |    ✓    |
| reservation:read    |      ✓      |     ✓     |    ✓\*     |  ✓\*  |        O        |   O    |    O    |
| reservation:update  |      ✓      |     ✓     |    ✓\*     |  ✓\*  |        O        |   O    |    -    |
| reservation:confirm |      ✓      |     ✓     |    ✓\*     |   -   |        -        |   -    |    -    |
| reservation:cancel  |      ✓      |     ✓     |    ✓\*     |   -   |        O        |   O    |    O    |
| **Operations**      |
| checkin:perform     |      ✓      |     ✓     |     ✓      |   ✓   |        -        |   ✓    |    -    |
| checkout:perform    |      ✓      |     ✓     |     ✓      |   ✓   |        -        |   ✓    |    -    |
| **Analytics**       |
| analytics:read:all  |      ✓      |     -     |     -      |   -   |        -        |   -    |    -    |
| analytics:read:org  |      ✓      |     ✓     |     -      |   -   |        -        |   -    |    -    |
| analytics:read:wh   |      ✓      |     ✓     |    ✓\*     |   -   |        -        |   -    |    -    |
| **Users**           |
| user:create         |      ✓      |     ✓     |     -      |   -   |        ✓        |   -    |    -    |
| user:read           |      ✓      |     ✓     |     -      |   -   |        O        |   -    |    -    |

**Legend:**

- ✓ = Full access
- ✓\* = Assigned warehouses only
- O = Own resources only
- P = Partner warehouses only

### Permission Enforcement

```typescript
// Middleware example
@UseGuards(JwtAuthGuard, RbacGuard)
@Permissions('reservation:read')
@Get('reservations')
async getReservations(@CurrentUser() user: User) {
  // RLS automatically filters by user's org
  return this.reservationService.findAll(user);
}
```

---

## Multi-Tenant Data Isolation

### Row-Level Security (RLS)

```sql
-- Enable RLS on all tenant tables
ALTER TABLE organizations ENABLE ROW LEVEL SECURITY;
ALTER TABLE warehouses ENABLE ROW LEVEL SECURITY;
ALTER TABLE berths ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE reservations ENABLE ROW LEVEL SECURITY;
ALTER TABLE berth_events ENABLE ROW LEVEL SECURITY;

-- Organization isolation policy
CREATE POLICY org_isolation ON reservations
  FOR ALL
  USING (org_id = current_setting('app.current_org_id')::uuid);

-- Warehouse-level access (for staff)
CREATE POLICY warehouse_access ON reservations
  FOR ALL
  USING (
    org_id = current_setting('app.current_org_id')::uuid
    AND (
      current_setting('app.user_role') IN ('org_admin', 'super_admin')
      OR warehouse_id = ANY(current_setting('app.warehouse_ids')::uuid[])
    )
  );

-- Super admin bypass
CREATE POLICY super_admin_bypass ON reservations
  FOR ALL
  USING (current_setting('app.user_role') = 'super_admin');
```

### Request Context Middleware

```typescript
@Injectable()
export class TenantContextMiddleware implements NestMiddleware {
  async use(req: Request, res: Response, next: NextFunction) {
    const user = req.user;

    if (user) {
      await this.dataSource.query(`
        SET LOCAL app.current_org_id = '${user.org_id}';
        SET LOCAL app.user_role = '${user.role}';
        SET LOCAL app.user_id = '${user.id}';
        SET LOCAL app.warehouse_ids = '${JSON.stringify(user.warehouse_ids)}';
      `);
    }

    next();
  }
}
```

---

## API Security

### Rate Limiting

```typescript
const rateLimits = {
  global: { windowMs: 60000, max: 1000 },
  auth: { windowMs: 60000, max: 10 },
  api: { windowMs: 60000, max: 100 },
  upload: { windowMs: 60000, max: 10 },
};
```

### CORS Configuration

```typescript
const corsOptions = {
  origin: [
    'https://app.berth-managerment.com',
    'https://*.berth-managerment.com',
    /\.berth-managerment\.com$/,
  ],
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-Request-ID'],
  exposedHeaders: ['X-RateLimit-Remaining'],
  credentials: true,
  maxAge: 86400,
};
```

### Input Validation

```typescript
// Validation pipe (NestJS)
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true, // Strip unknown properties
    forbidNonWhitelisted: true, // Throw on unknown
    transform: true, // Auto-transform types
    disableErrorMessages: false,
  }),
);

// Example DTO
class CreateReservationDto {
  @IsUUID()
  warehouse_id: string;

  @IsDateString()
  scheduled_date: string;

  @Matches(/^([01]\d|2[0-3]):([0-5]\d)$/)
  scheduled_start_time: string;

  @IsIn(['inbound', 'outbound'])
  reservation_type: string;

  @IsIn(['ambient', 'chilled', 'frozen'])
  @IsOptional()
  temperature_zone?: string;

  @MaxLength(500)
  @IsOptional()
  handling_notes?: string;
}
```

### SQL Injection Prevention

```typescript
// Always use parameterized queries (TypeORM)
const reservations = await this.reservationRepo
  .createQueryBuilder('r')
  .where('r.warehouse_id = :warehouseId', { warehouseId })
  .andWhere('r.scheduled_date = :date', { date })
  .getMany();

// Never concatenate user input
// BAD: `WHERE id = '${userId}'`
// GOOD: `WHERE id = $1`, [userId]
```

### XSS Prevention

```typescript
// Content Security Policy
const cspPolicy = {
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'", "'strict-dynamic'"],
    styleSrc: ["'self'", "'unsafe-inline'"],
    imgSrc: ["'self'", 'data:', 'https:'],
    connectSrc: ["'self'", 'wss:', 'https://api.berth-managerment.com'],
    fontSrc: ["'self'", 'https://fonts.gstatic.com'],
    objectSrc: ["'none'"],
    frameAncestors: ["'none'"],
    upgradeInsecureRequests: [],
  },
};
```

---

## Data Protection

### Encryption at Rest

| Data Type         | Encryption | Key Management         |
| ----------------- | ---------- | ---------------------- |
| Database (RDS)    | AES-256    | AWS KMS                |
| File Storage (S3) | AES-256    | SSE-S3                 |
| Cache (Redis)     | AES-256    | ElastiCache encryption |
| Backups           | AES-256    | AWS KMS                |

### Encryption in Transit

| Connection     | Protocol | Minimum Version |
| -------------- | -------- | --------------- |
| Client → CDN   | TLS      | 1.2             |
| CDN → ALB      | TLS      | 1.2             |
| ALB → App      | TLS      | 1.2             |
| App → Database | TLS      | 1.2             |
| App → Redis    | TLS      | 1.2             |

### Secrets Management

```typescript
// AWS Secrets Manager
const secrets = {
  database: 'berth-managerment/prod/database',
  jwt: 'berth-managerment/prod/jwt-keys',
  twilio: 'berth-managerment/prod/twilio',
  sendgrid: 'berth-managerment/prod/sendgrid',
  wms_api_keys: 'berth-managerment/prod/wms-keys',
};

// Rotation: Every 90 days
// Access: IAM role-based
```

### PII Handling

| Data Field     | Classification | Storage         | Retention        |
| -------------- | -------------- | --------------- | ---------------- |
| Email          | PII            | Encrypted       | Account lifetime |
| Phone          | PII            | Encrypted       | Account lifetime |
| Password       | Sensitive      | Hashed (bcrypt) | Until changed    |
| Driver license | PII            | Encrypted       | Account lifetime |
| Vehicle plate  | Identifiable   | Plain           | 2 years          |
| GPS location   | Sensitive      | Not stored      | N/A              |

---

## Audit Logging

### Audit Events

```typescript
enum AuditEvent {
  // Auth
  USER_LOGIN = 'user.login',
  USER_LOGOUT = 'user.logout',
  USER_LOGIN_FAILED = 'user.login_failed',
  PASSWORD_CHANGED = 'user.password_changed',

  // Resources
  RESERVATION_CREATED = 'reservation.created',
  RESERVATION_CONFIRMED = 'reservation.confirmed',
  RESERVATION_CANCELLED = 'reservation.cancelled',
  CHECKIN_PERFORMED = 'operation.checkin',
  CHECKOUT_PERFORMED = 'operation.checkout',

  // Admin
  USER_CREATED = 'user.created',
  ROLE_CHANGED = 'user.role_changed',
  SETTINGS_UPDATED = 'settings.updated',

  // Data access
  DATA_EXPORTED = 'data.exported',
  REPORT_GENERATED = 'report.generated',
}
```

### Audit Log Schema

```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  event_type VARCHAR(100) NOT NULL,
  actor_id UUID REFERENCES users(id),
  actor_type VARCHAR(50), -- 'user', 'system', 'api_key'
  org_id UUID,
  resource_type VARCHAR(50),
  resource_id UUID,
  action VARCHAR(50),
  old_values JSONB,
  new_values JSONB,
  ip_address INET,
  user_agent TEXT,
  request_id UUID,
  success BOOLEAN DEFAULT true,
  error_message TEXT
);

CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_org ON audit_logs(org_id);
CREATE INDEX idx_audit_actor ON audit_logs(actor_id);
CREATE INDEX idx_audit_resource ON audit_logs(resource_type, resource_id);
```

---

## Compliance

### Security Standards

| Standard      | Status    | Notes                 |
| ------------- | --------- | --------------------- |
| OWASP Top 10  | Compliant | Automated scanning    |
| SOC 2 Type II | Planned   | Year 2                |
| ISO 27001     | Planned   | Year 2                |
| GDPR          | Compliant | Data handling         |
| PCI DSS       | N/A       | No payment processing |

### Security Testing

| Test Type        | Frequency    | Tool          |
| ---------------- | ------------ | ------------- |
| SAST             | Every commit | SonarQube     |
| DAST             | Weekly       | OWASP ZAP     |
| Dependency scan  | Daily        | Snyk          |
| Penetration test | Quarterly    | External firm |
| Security review  | Per release  | Internal team |

---

[Back: Integrations](04-integrations.md) | [Index](00-index.md) | [Next: NFR](06-nfr.md)
