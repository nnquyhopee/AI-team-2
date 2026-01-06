# Phase 02 - Database Foundation Implementation

**Completion Date**: 2025-12-20
**Status**: Complete
**Technology Stack**: PostgreSQL 16, TypeORM, NestJS

---

## Overview

Phase 02 establishes the complete database foundation for the berth management system. This phase implements:

- 10 core TypeORM entities with proper relationships
- 4 progressive database migrations
- Row-Level Security (RLS) policies for multi-tenant isolation
- Partitioned reservations table with monthly splits
- Materialized views for analytics
- Development seed data with test fixtures
- Database module integration with NestJS

## Implementation Details

### File Structure

```
apps/api/src/database/
├── database.module.ts              # NestJS database module
├── data-source.ts                  # TypeORM DataSource configuration
├── entities/
│   ├── index.ts                    # Entity barrel export
│   ├── base.entity.ts              # Base entity with audit fields
│   ├── organization.entity.ts      # Multi-tenant root
│   ├── warehouse.entity.ts         # Physical locations
│   ├── berth.entity.ts             # Loading docks/bays
│   ├── warehouse-settings.entity.ts # Per-warehouse config
│   ├── user.entity.ts              # System users & roles
│   ├── transport-company.entity.ts # Trucking companies
│   ├── driver.entity.ts            # Truck drivers
│   ├── reservation.entity.ts       # Core booking (partitioned)
│   ├── berth-event.entity.ts       # Audit trail events
│   └── approval-request.entity.ts  # Approval workflows (future)
├── migrations/
│   ├── 1734600000000-create-core-tables.ts
│   ├── 1734600100000-create-reservations-partitioned.ts
│   ├── 1734600200000-enable-rls.ts
│   └── 1734600300000-create-analytics-views.ts
├── seeds/
│   ├── dev-seed.ts                 # Development seed functions
│   └── run-seed.ts                 # Seed runner script
├── run-migrations.ts               # Migration execution script
├── revert-migration.ts             # Migration reversion script
└── test-rls-partitions.ts         # RLS & partition testing
```

### Core Entities

#### 1. Organization (Multi-Tenant Root)

**Purpose**: Data isolation boundary for multi-tenant system

```typescript
@Entity('organizations')
export class Organization extends BaseEntity {
  @Column({ length: 255 })
  name: string;

  @Column({ length: 50 })
  type: 'warehouse_operator' | 'transport_company' | 'shipper';

  @Column({ length: 100, unique: true, nullable: true })
  subdomain: string;

  @Column({ type: 'text', nullable: true })
  logo_url: string;

  @Column({ length: 255, nullable: true })
  contact_email: string;

  @Column({ length: 50, nullable: true })
  contact_phone: string;

  @Column({ type: 'text', nullable: true })
  address: string;

  @Column({ type: 'jsonb', default: '{}' })
  settings: Record<string, unknown>;

  @Column({ length: 50, default: 'active' })
  status: 'active' | 'suspended' | 'deleted';
}
```

**Key Features**:

- Subdomain for multi-tenant URL routing
- Type determines which features are available
- Settings JSONB for extensible configuration
- All data queries filtered by org_id via RLS policies

#### 2. Warehouse

**Purpose**: Physical warehouse locations under an organization

```typescript
@Entity('warehouses')
export class Warehouse extends BaseEntity {
  @Index()
  @Column('uuid')
  org_id: string;

  @ManyToOne(() => Organization, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'org_id' })
  organization: Organization;

  @Column({ length: 255 })
  name: string;

  @Column({ length: 50, nullable: true })
  code: string;

  @Column({ type: 'text', nullable: true })
  address: string;

  @Column({ type: 'decimal', precision: 10, scale: 8, nullable: true })
  latitude: number;

  @Column({ type: 'decimal', precision: 11, scale: 8, nullable: true })
  longitude: number;

  @Column({ length: 50, default: 'Asia/Tokyo' })
  timezone: string;

  @Column({ length: 50, default: 'active' })
  status: 'active' | 'maintenance' | 'closed';
}
```

**Key Features**:

- Per-organization scope ensures isolation
- Timezone for scheduling calculations
- Geographic coordinates for mapping
- Status tracking for operational control

#### 3. Berth

**Purpose**: Individual loading docks/bays

```typescript
@Entity('berths')
export class Berth extends BaseEntity {
  @Index()
  @Column('uuid')
  warehouse_id: string;

  @ManyToOne(() => Warehouse, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'warehouse_id' })
  warehouse: Warehouse;

  @Column({ length: 100 })
  name: string;

  @Column({ length: 20, nullable: true })
  code: string;

  @Column({ type: 'decimal', precision: 10, scale: 2, nullable: true })
  capacity_tons: number;

  @Column({ type: 'varchar', array: true, default: '{}' })
  vehicle_types: string[];

  @Index()
  @Column({ type: 'varchar', length: 50, default: 'ambient' })
  temperature_zone: 'ambient' | 'chilled' | 'frozen';

  @Column({ type: 'varchar', array: true, default: '{}' })
  special_equipment: string[];

  @Column({ length: 50, default: 'available' })
  status: 'available' | 'occupied' | 'maintenance' | 'inactive';

  @Column({ type: 'int', default: 0 })
  sort_order: number;
}
```

**Key Features**:

- Temperature zones support cold chain
- Vehicle type restrictions
- Capacity limits
- Special equipment tracking (scales, cranes, etc.)
- Sort order for UI display sequence

#### 4. Reservation (Partitioned)

**Purpose**: Core booking entity with partitioned storage

```typescript
@Entity('reservations')
export class Reservation {
  @Column('uuid', { primary: true })
  id: string;

  @Column({ type: 'date', primary: true }) // Partition key
  scheduled_date: Date;

  @Index()
  @Column({ length: 50 })
  reservation_number: string;

  @Index()
  @Column('uuid')
  org_id: string;

  @Index()
  @Column('uuid')
  warehouse_id: string;

  @Column('uuid', { nullable: true })
  berth_id: string;

  // Parties (flexible references)
  @Column('uuid', { nullable: true })
  transport_company_id: string;

  @Column('uuid', { nullable: true })
  driver_id: string;

  @Column('uuid', { nullable: true })
  shipper_id: string;

  // Scheduling
  @Column({ type: 'varchar', length: 50 })
  reservation_type: 'inbound' | 'outbound';

  @Column({ type: 'time' })
  scheduled_start_time: string;

  @Column({ type: 'time' })
  scheduled_end_time: string;

  @Column({ length: 20, default: 'normal' })
  priority: 'normal' | 'high' | 'emergency';

  @Column({ type: 'boolean', default: false })
  is_emergency: boolean;

  // Cargo Details
  @Column({ length: 255, nullable: true })
  cargo_type: string;

  @Column({ type: 'int', nullable: true })
  cargo_quantity: number;

  @Column({ length: 50, nullable: true })
  cargo_unit: string;

  @Column({ type: 'decimal', precision: 10, scale: 2, nullable: true })
  cargo_weight_kg: number;

  @Index()
  @Column({ type: 'varchar', length: 50, default: 'ambient' })
  temperature_zone: 'ambient' | 'chilled' | 'frozen';

  @Column({ type: 'text', nullable: true })
  handling_notes: string;

  @Column({ type: 'jsonb', nullable: true })
  cargo_details: Record<string, unknown>;

  @Column({ type: 'text', nullable: true })
  delivery_slip_url: string;

  // Status Tracking
  @Index()
  @Column({ type: 'varchar', length: 50, default: 'scheduled' })
  status: ReservationStatus;

  // Timestamps (all nullable until reached)
  @Column({ type: 'timestamp', nullable: true })
  gate_arrival_time: Date;

  @Column({ type: 'timestamp', nullable: true })
  berth_arrival_time: Date;

  @Column({ type: 'timestamp', nullable: true })
  work_start_time: Date;

  @Column({ type: 'timestamp', nullable: true })
  inspection_time: Date;

  @Column({ type: 'timestamp', nullable: true })
  work_end_time: Date;

  @Column({ type: 'timestamp', nullable: true })
  departure_time: Date;

  // Vehicle Info
  @Column({ length: 50, nullable: true })
  vehicle_type: string;

  @Index()
  @Column({ length: 50, nullable: true })
  vehicle_plate: string;

  @Column({ length: 255, nullable: true })
  driver_name: string;

  @Column({ length: 50, nullable: true })
  driver_phone: string;

  // WMS Integration
  @Column({ length: 255, nullable: true })
  wms_order_id: string;

  @Column({ length: 50, nullable: true })
  wms_sync_status: 'pending' | 'synced' | 'failed';

  @Column({ type: 'timestamp', nullable: true })
  wms_synced_at: Date;

  // Confirmation Workflow
  @Column({ type: 'timestamp', nullable: true })
  confirmed_at: Date;

  @Column('uuid', { nullable: true })
  confirmed_by: string;

  // Bill of Lading (BOL)
  @Column({ length: 100, nullable: true })
  bol_number: string;

  @Column({ type: 'timestamp', nullable: true })
  bol_signed_at: Date;

  @Column({ type: 'text', nullable: true })
  bol_signature_url: string;

  @Column({ type: 'text', nullable: true })
  bol_pdf_url: string;

  // Cancellation
  @Column({ type: 'timestamp', nullable: true })
  cancelled_at: Date;

  @Column('uuid', { nullable: true })
  cancelled_by: string;

  @Column({ type: 'text', nullable: true })
  cancellation_reason: string;

  // Notes
  @Column({ type: 'text', nullable: true })
  notes: string;

  @Column({ type: 'text', nullable: true })
  internal_notes: string;

  // Audit
  @Column('uuid', { nullable: true })
  created_by: string;

  @Column({ type: 'timestamp', default: () => 'NOW()' })
  created_at: Date;

  @Column({ type: 'timestamp', default: () => 'NOW()' })
  updated_at: Date;
}
```

**Key Features**:

- Composite primary key: (id, scheduled_date)
- Monthly partitions by scheduled_date
- Complete workflow tracking
- WMS integration fields
- JSONB cargo_details for flexibility
- Bill of Lading tracking
- Cancellation audit trail

#### 5. User

**Purpose**: System users with role-based access

```typescript
@Entity('users')
export class User extends BaseEntity {
  @Index()
  @Column({ length: 255, unique: true })
  email: string;

  @Column({ length: 255 })
  password_hash: string;

  @Column({ length: 100, nullable: true })
  first_name: string;

  @Column({ length: 100, nullable: true })
  last_name: string;

  @Column({ length: 50, nullable: true })
  phone: string;

  @Column({ type: 'varchar', length: 50 })
  role:
    | 'super_admin'
    | 'org_admin'
    | 'warehouse_manager'
    | 'warehouse_staff'
    | 'transport_admin'
    | 'driver'
    | 'shipper';

  @Index()
  @Column('uuid', { nullable: true })
  org_id: string;

  @Column({ type: 'uuid', array: true, default: '{}' })
  warehouse_ids: string[];

  @Column({ length: 50, default: 'active' })
  status: 'active' | 'suspended' | 'deleted';

  @Column({ type: 'timestamp', nullable: true })
  last_login_at: Date;
}
```

**Key Features**:

- 7 role types for granular access control
- Multi-warehouse access support
- Email-based authentication
- Bcrypt password hashing (enforced in seed)
- Login tracking for security audit

#### 6. Other Core Entities

**TransportCompany**:

- Performance metrics (on_time_rate, no_show_rate)
- Contact information
- Used in driver assignments and reservation tracking

**Driver**:

- Vehicle information (plate, type)
- Association with TransportCompany
- License and contact fields

**BerthEvent** (Audit Trail):

- Records all status transitions
- JSONB metadata for event-specific data
- Types: gate_arrival, berth_arrival, work_start, work_end, departure, anpr_scan, manual_override

**WarehouseSettings**:

- Per-warehouse configuration
- Booking rules and constraints
- Time slot and working hours
- Hardware capability flags

### Database Migrations

#### Migration 1: Create Core Tables (1734600000000)

Creates base entities:

- Organizations (3 types)
- Warehouses (per org)
- Berths (per warehouse)
- Users (7 roles)
- TransportCompanies & Drivers
- WarehouseSettings
- ApprovalRequests (reserved)

**Indexes**:

- `idx_org_subdomain`: Multi-tenant routing
- `idx_org_type`: Organization filtering
- `idx_wh_org`: Warehouse org filtering
- `idx_berth_warehouse`: Berth lookup
- `idx_berth_temp_zone`: Temperature zone filtering

#### Migration 2: Create Partitioned Reservations (1734600100000)

Creates partitioned reservations table:

- Composite primary key: (id, scheduled_date)
- Monthly partitions (12 months ahead)
- Partition naming: reservations_YYYY_MM
- Automatic partition overflow handling

**Indexes**:

- `idx_reservations_warehouse_date`: Main query pattern
- `idx_reservations_status`: Status filtering
- `idx_reservations_org_id`: RLS optimization
- `idx_reservations_vehicle_plate`: ANPR lookups
- `idx_reservations_wms_order_id`: WMS integration

**Partition Strategy**:

```sql
-- Example: November 2025
CREATE TABLE reservations_2025_11 PARTITION OF reservations
  FOR VALUES FROM ('2025-11-01') TO ('2025-12-01');
```

#### Migration 3: Enable Row-Level Security (1734600200000)

Enables RLS on sensitive tables:

- **reservations**: `org_id = current_setting('app.current_org_id')`
- **warehouses**: `org_id = current_setting('app.current_org_id')`
- **berths**: Via warehouse org_id

**RLS Enforcement**:
Middleware sets org context per request:

```typescript
await dataSource.query('SET LOCAL app.current_org_id = $1', [user.org_id]);
```

#### Migration 4: Create Analytics Views (1734600300000)

Creates materialized view:

```sql
CREATE MATERIALIZED VIEW daily_berth_metrics AS
SELECT
  warehouse_id,
  DATE(scheduled_date) AS date,
  berth_id,
  COUNT(*) AS total_reservations,
  AVG(EXTRACT(EPOCH FROM (work_start_time - gate_arrival_time))/60) AS avg_wait_minutes,
  AVG(EXTRACT(EPOCH FROM (work_end_time - work_start_time))/60) AS avg_work_minutes,
  AVG(EXTRACT(EPOCH FROM (departure_time - gate_arrival_time))/60) AS avg_total_minutes,
  COUNT(*) FILTER (WHERE status = 'departed') AS completed_count,
  COUNT(*) FILTER (WHERE status = 'no_show') AS no_show_count
FROM reservations
WHERE gate_arrival_time IS NOT NULL
GROUP BY warehouse_id, DATE(scheduled_date), berth_id;

CREATE UNIQUE INDEX ON daily_berth_metrics (warehouse_id, date, berth_id);
```

**Refresh Strategy**: Every 15 minutes via cron job

### NestJS Module Integration

**database.module.ts** provides TypeORM configuration:

```typescript
@Module({
  imports: [
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'postgres',
        host: config.get('DB_HOST'),
        port: config.get<number>('DB_PORT'),
        username: config.get('DB_USER'),
        password: config.get('DB_PASSWORD'),
        database: config.get('DB_NAME'),
        entities: [__dirname + '/entities/*.entity{.ts,.js}'],
        migrations: [__dirname + '/migrations/*{.ts,.js}'],
        synchronize: false, // Migrations only
        logging: config.get('NODE_ENV') === 'development',
      }),
    }),
  ],
})
export class DatabaseModule {}
```

**Key Design Decisions**:

- `synchronize: false`: All changes via migrations (safer for production)
- Async configuration: Respects environment variables
- Logging enabled in development for SQL visibility

### Development Seed Data

Run `npm run db:seed` to populate test data:

**Organizations**:

- Tokyo Logistics Corp (warehouse_operator)

**Warehouses**:

- Tokyo DC (TKY-DC1) with Asia/Tokyo timezone

**Berths** (5 test units):

- B1, B2: ambient
- B3: chilled (5C)
- B4: frozen (-18C)
- B5: ambient

**Users** (5 test accounts):

1. superadmin@berth-managerment.com (super_admin) - Password: Admin123!
2. warehouse.manager@tokyo-logistics.com (warehouse_manager)
3. warehouse.staff@tokyo-logistics.com (warehouse_staff)
4. transport.admin@tokyo-logistics.com (transport_admin)
5. driver@tokyo-logistics.com (driver)

**TransportCompanies**:

- Sample Logistics Inc. (default metrics)

**Drivers**:

- 2 sample drivers assigned to transport company

### Testing & Validation

**test-rls-partitions.ts** validates:

- Organization isolation via RLS policies
- Partition assignment correctness
- Metadata integrity
- Query performance on partitions

**Run tests**:

```bash
npm run db:test
```

## Configuration Requirements

### Environment Variables

```env
DB_HOST=localhost           # PostgreSQL host
DB_PORT=5433              # PostgreSQL port
DB_USER=berth_admin       # Database user
DB_PASSWORD=...           # Database password (minimum 12 chars for prod)
DB_NAME=berth_managerment # Database name
DB_SSL=false              # SSL enforcement (true for production)
NODE_ENV=development      # Environment (development/staging/production)
```

### PostgreSQL Setup

```bash
# Create user
createuser berth_admin --createdb --password

# Create database
createdb -U berth_admin berth_managerment

# Verify connection
psql -h localhost -U berth_admin -d berth_managerment
```

## Maintenance & Operations

### Running Migrations

```bash
# Apply pending migrations
npm run db:migrate

# Revert last migration (use carefully)
npm run db:revert

# Generate migration from entity changes
npm run typeorm migration:generate -- -n MigrationName
```

### Monitoring

**Check partition usage**:

```sql
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE tablename LIKE 'reservations%'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

**Monitor slow queries**:

```sql
SELECT
  query,
  calls,
  mean_exec_time,
  max_exec_time
FROM pg_stat_statements
WHERE query LIKE '%reservations%'
ORDER BY mean_exec_time DESC
LIMIT 10;
```

## Security Considerations

- [x] Row-Level Security (RLS) enabled
- [x] Parameterized queries (TypeORM QueryBuilder)
- [x] Bcrypt password hashing
- [x] Audit trail (berth_events)
- [x] UUID primary keys (not sequential)
- [x] SSL support for database connections
- [x] Environment variable configuration (no hardcoding)

## Performance Characteristics

### Query Patterns

**Reservation lookup by warehouse & date**:

```sql
SELECT * FROM reservations
WHERE warehouse_id = $1
  AND scheduled_date >= $2
  AND scheduled_date < $3;
```

- Uses: `idx_reservations_warehouse_date`
- Partition pruning: Automatic via scheduled_date

**Status filtering**:

```sql
SELECT * FROM reservations
WHERE status = $1
  AND org_id = $2;
```

- Uses: `idx_reservations_status`
- RLS: Enforced via policy

**Berth event tracking**:

```sql
SELECT * FROM berth_events
WHERE reservation_id = $1
ORDER BY timestamp DESC;
```

- Uses: `idx_berth_events_reservation`

### Index Coverage

- 8 strategic indexes
- Composite index for common query pattern
- Partial indexes on boolean flags
- JSONB operator classes for flexible queries

### Connection Pooling

- NestJS TypeORM default: 10 connections
- Recommended pool: 20-30 per app instance
- Maximum connections: 100 (PostgreSQL default)
- Use PgBouncer for connection pooling at scale

## Phase 03 Integration Points

### API Layer (Planned)

- REST endpoints for CRUD operations
- QueryBuilder for complex filtering
- Pagination support via partition keys
- Real-time updates via WebSocket

### Auth Integration

- User entity linked to auth module
- Role-based access control (RBAC)
- Organization context per request
- RLS enforcement via middleware

### WMS Integration

- Reservation `wms_order_id` mapping
- `wms_sync_status` tracking
- Webhook handlers for status updates
- Reconciliation reports

## Known Limitations & Future Enhancements

1. **Partition Management**: Currently manual creation. Auto-creation planned for Phase 03.
2. **Archive Strategy**: Need S3/Glacier integration for old partitions (Phase 04).
3. **Read Replicas**: Not configured for analytics queries (Phase 04).
4. **Sharding**: Multi-region deployment planning (Phase 05+).

## References

- TypeORM Documentation: https://typeorm.io
- PostgreSQL 16 Partitioning: https://www.postgresql.org/docs/16/ddl-partitioning.html
- Row-Level Security: https://www.postgresql.org/docs/16/ddl-rowsecurity.html
- NestJS TypeORM: https://docs.nestjs.com/techniques/database

---

**Last Updated**: 2025-12-20
**Next Phase**: Phase 03 - API Integration
**Maintainers**: Database Architecture Team
