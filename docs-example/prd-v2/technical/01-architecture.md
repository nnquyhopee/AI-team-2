# System Architecture

[Index](00-index.md) | [Next: Data Model](02-data-model.md)

---

## Architecture Diagram

```
┌───────────────────────────────────────────────────────────────────────────┐
│                              Internet                                       │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────────────┐
│                         Route 53 (DNS)                                       │
│                      berth-managerment.com, *.berth-managerment.com                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────────────┐
│                         CloudFront (CDN)                                     │
│  - Static assets (S3 origin)                                                │
│  - API caching (ALB origin)                                                 │
│  - SSL termination                                                          │
│  - Edge locations worldwide                                                 │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────────────┐
│                     Application Load Balancer (ALB)                          │
│  - WAF protection (OWASP rules)                                             │
│  - Rate limiting (100 req/min per IP)                                       │
│  - SSL termination                                                          │
│  - Health checks                                                            │
│  - Sticky sessions (WebSocket)                                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────────────┐
│                          VPC (10.0.0.0/16)                                  │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │                      Public Subnet (10.0.1.0/24)                        │ │
│ │  ┌─────────────────────┐  ┌─────────────────────┐                      │ │
│ │  │   NAT Gateway       │  │   Bastion Host      │                      │ │
│ │  └─────────────────────┘  └─────────────────────┘                      │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │                     Private Subnet (10.0.2.0/24)                        │ │
│ │  ┌───────────────────────────────────────────────────────────────────┐  │ │
│ │  │                    ECS Fargate Cluster                            │  │ │
│ │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │  │ │
│ │  │  │ API Service │  │ WS Service  │  │ Worker      │              │  │ │
│ │  │  │ (2+ tasks)  │  │ (2+ tasks)  │  │ (2+ tasks)  │              │  │ │
│ │  │  │ NestJS      │  │ Socket.io   │  │ BullMQ      │              │  │ │
│ │  │  └─────────────┘  └─────────────┘  └─────────────┘              │  │ │
│ │  └───────────────────────────────────────────────────────────────────┘  │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │                     Data Subnet (10.0.3.0/24)                           │ │
│ │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐        │ │
│ │  │ Aurora          │  │ ElastiCache     │  │ S3 VPC          │        │ │
│ │  │ PostgreSQL      │  │ Redis Cluster   │  │ Endpoint        │        │ │
│ │  │ (Multi-AZ)      │  │ (Cluster Mode)  │  │                 │        │ │
│ │  └─────────────────┘  └─────────────────┘  └─────────────────┘        │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │                     Connectivity                                        │ │
│ │  ┌──────────────┐      ┌──────────────┐                                 │ │
│ │  │ VPN Gateway  │◄────►│ AWS IoT Core │                                 │ │
│ │  └──────▲───────┘      └──────▲───────┘                                 │ │
│ └─────────┼─────────────────────┼─────────────────────────────────────────┘ │
└───────────┼─────────────────────┼───────────────────────────────────────────┘
            │                     │
┌───────────▼─────────────────────▼───────────┐
│           On-Premise Warehouse              │
│  - WMS Server (via VPN)                     │
│  - ANPR Cameras / Gates (via IoT Core/API)  │
└─────────────────────────────────────────────┘
```

---

## AWS Services

### Compute

| Service                       | Purpose                   | Configuration           |
| ----------------------------- | ------------------------- | ----------------------- |
| **ECS Fargate**               | Container orchestration   | 2+ tasks per service    |
| **Auto Scaling**              | Scale based on CPU/memory | 50-80% thresholds       |
| **Application Load Balancer** | Traffic distribution      | Health checks every 30s |

### Database

| Service               | Purpose                | Configuration            |
| --------------------- | ---------------------- | ------------------------ |
| **Aurora PostgreSQL** | Primary database       | db.r6g.large, Multi-AZ   |
| **Read Replica**      | Analytics queries      | 1 replica                |
| **ElastiCache Redis** | Cache, sessions, queue | cache.r6g.large, cluster |

### Storage

| Service        | Purpose      | Configuration         |
| -------------- | ------------ | --------------------- |
| **S3**         | File storage | Standard, versioned   |
| **CloudFront** | CDN          | Global edge locations |

### Security

| Service             | Purpose                  | Configuration   |
| ------------------- | ------------------------ | --------------- |
| **Cognito**         | User authentication      | User pools, MFA |
| **WAF**             | Web application firewall | OWASP rules     |
| **GuardDuty**       | Threat detection         | Enabled         |
| **Secrets Manager** | Secrets storage          | Auto-rotation   |
| **KMS**             | Encryption keys          | AES-256         |

### Monitoring

| Service               | Purpose             | Configuration       |
| --------------------- | ------------------- | ------------------- |
| **CloudWatch**        | Logs, metrics       | 30-day retention    |
| **X-Ray**             | Distributed tracing | Full sampling       |
| **CloudWatch Alarms** | Alerting            | P1/P2/P3 thresholds |

### Networking

| Service              | Purpose                 | Configuration        |
| -------------------- | ----------------------- | -------------------- |
| **VPC**              | Network isolation       | 10.0.0.0/16          |
| **Route 53**         | DNS management          | Multi-domain         |
| **NAT Gateway**      | Outbound internet       | HA (2 AZs)           |
| **Site-to-Site VPN** | On-premise connectivity | Redundant tunnels    |
| **IoT Core**         | Hardware integration    | MQTT / Device Shadow |

---

## Tech Stack

### Frontend

| Technology           | Version | Purpose           |
| -------------------- | ------- | ----------------- |
| **React**            | 18.x    | UI framework      |
| **TypeScript**       | 5.x     | Type safety       |
| **TanStack Router**  | 1.x     | Routing           |
| **TanStack Query**   | 5.x     | Data fetching     |
| **MUI**              | 7.x     | Component library |
| **Socket.io-client** | 4.x     | Real-time updates |
| **Vite**             | 5.x     | Build tool        |

### Backend

| Technology     | Version | Purpose          |
| -------------- | ------- | ---------------- |
| **NestJS**     | 10.x    | API framework    |
| **TypeScript** | 5.x     | Type safety      |
| **TypeORM**    | 0.3.x   | ORM              |
| **Socket.io**  | 4.x     | WebSocket server |
| **BullMQ**     | 4.x     | Job queue        |
| **Passport**   | 0.7.x   | Authentication   |

### Database

| Technology     | Version | Purpose                |
| -------------- | ------- | ---------------------- |
| **PostgreSQL** | 16.x    | Primary database       |
| **Redis**      | 7.x     | Cache, queue, sessions |

### Infrastructure

| Technology          | Purpose                 |
| ------------------- | ----------------------- |
| **Docker**          | Containerization        |
| **AWS ECS Fargate** | Container orchestration |
| **Terraform**       | Infrastructure as code  |
| **GitHub Actions**  | CI/CD                   |

---

## Key Architectural Decisions

### 1. Modular Monolith

**Decision**: Single NestJS application with logical modules

**Rationale**:

- Faster development
- Simpler deployment
- No inter-service network overhead
- Can split to microservices later if needed

**Modules**:

```
src/
├── auth/           # Authentication
├── organizations/  # Multi-tenancy
├── warehouses/     # Warehouse management
├── reservations/   # Booking system
├── operations/     # Check-in/out
├── analytics/      # Reports
├── integrations/   # WMS, hardware
├── notifications/  # SMS, email
└── common/         # Shared utilities
```

### 2. PostgreSQL Row-Level Security

**Decision**: Multi-tenant via RLS, not DB-per-tenant

**Rationale**:

- Single database = simpler operations
- RLS = automatic filtering by org_id
- Cross-org analytics possible (admin only)
- Cost-effective

**Implementation**:

```sql
ALTER TABLE reservations ENABLE ROW LEVEL SECURITY;

CREATE POLICY org_isolation ON reservations
  FOR ALL
  USING (org_id = current_setting('app.current_org_id')::uuid);
```

### 3. WebSocket for Real-time

**Decision**: Socket.io (not SSE or polling)

**Rationale**:

- Bidirectional (server push + client ack)
- <100ms latency required for dashboard
- Connection efficiency (1 vs. 240 req/min polling)
- Fallback: Polling every 15 sec if WebSocket fails

### 4. Event-Driven Background Jobs

**Decision**: BullMQ (Redis-backed queue)

**Rationale**:

- WMS sync can fail → retry logic
- Email/SMS async (don't block API)
- Analytics aggregation (scheduled)

**Job Types**:

```typescript
// Job queue definitions
const queues = {
  'send-sms': { retries: 3, backoff: 'exponential' },
  'send-email': { retries: 3, backoff: 'exponential' },
  'wms-sync': { retries: 5, backoff: 'exponential' },
  'aggregate-metrics': { cron: '*/15 * * * *' },
  'generate-reports': { cron: '0 8 * * *' },
};
```

### 5. AWS-First Infrastructure

**Decision**: AWS managed services

**Rationale**:

- Enterprise-grade reliability
- Managed scaling
- Compliance certifications
- Japan region (ap-northeast-1)

---

## Scalability

### Horizontal Scaling

| Component            | Scaling Method   | Trigger            |
| -------------------- | ---------------- | ------------------ |
| API containers       | ECS Auto Scaling | CPU > 70%          |
| WebSocket containers | ECS Auto Scaling | Connections > 1000 |
| Worker containers    | ECS Auto Scaling | Queue depth > 100  |

### Database Scaling

| Strategy                       | When to Apply           |
| ------------------------------ | ----------------------- |
| Read replicas                  | Analytics queries heavy |
| Connection pooling (PgBouncer) | Connection limits       |
| Table partitioning             | Reservations > 10M rows |
| Sharding                       | Multi-region deployment |

### Cache Strategy

| Data Type          | TTL    | Invalidation     |
| ------------------ | ------ | ---------------- |
| User sessions      | 1 hour | On logout        |
| Berth availability | 5 min  | On status change |
| Warehouse settings | 1 hour | On update        |
| Analytics cache    | 15 min | On refresh       |

---

## High Availability

### Multi-AZ Deployment

```
              ┌─────────────────┐
              │   Route 53      │
              │   (Failover)    │
              └────────┬────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
┌───────▼───────┐            ┌───────▼───────┐
│     AZ-a      │            │     AZ-c      │
│ ┌───────────┐ │            │ ┌───────────┐ │
│ │ ECS Tasks │ │            │ │ ECS Tasks │ │
│ └───────────┘ │            │ └───────────┘ │
│ ┌───────────┐ │            │ ┌───────────┐ │
│ │ Aurora    │◄──Replication──►│ Aurora    │ │
│ │ Primary   │ │            │ │ Standby   │ │
│ └───────────┘ │            │ └───────────┘ │
│ ┌───────────┐ │            │ ┌───────────┐ │
│ │ Redis     │◄──Replication──►│ Redis     │ │
│ │ Primary   │ │            │ │ Replica   │ │
│ └───────────┘ │            │ └───────────┘ │
└───────────────┘            └───────────────┘
```

### Disaster Recovery

| Metric | Target   | Strategy               |
| ------ | -------- | ---------------------- |
| RTO    | < 1 hour | Automated failover     |
| RPO    | < 5 min  | Continuous replication |

---

## Security Layers

| Layer           | Protection                                 |
| --------------- | ------------------------------------------ |
| **Network**     | VPC, private subnets, security groups      |
| **Edge**        | CloudFront, WAF, rate limiting             |
| **Application** | JWT auth, RBAC, input validation           |
| **Data**        | RLS, encryption at rest (AES-256), TLS 1.3 |
| **Secrets**     | AWS Secrets Manager, no hardcoded secrets  |
| **Audit**       | CloudTrail, application audit logs         |

---

[Index](00-index.md) | [Next: Data Model](02-data-model.md)
