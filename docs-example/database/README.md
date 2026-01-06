# berth-managerment Database Documentation

PostgreSQL 16 database schema and documentation for berth-managerment Warehouse Berth Management System.

**Status**: Phase 02 Database Foundation Complete (2025-12-20)

- TypeORM entities and migrations implemented
- Row-Level Security (RLS) enabled
- 10 core tables with partitioning strategy
- Development seed data with test fixtures

## Files

- **`erd.html`**: Interactive Entity-Relationship Diagram (ERD) using Mermaid.js
- **`README.md`** (this file): Comprehensive database documentation
- Migration files at `apps/api/src/database/migrations/`
- Entity definitions at `apps/api/src/database/entities/`
- Development seed at `apps/api/src/database/seeds/dev-seed.ts`

## Quick Start

### View ERD Diagram

Open `erd.html` in a web browser:

- No build process required
- Interactive diagram with zoom controls
- 3 views: Full ERD, Core Tables Only, Analytics Layer
- Download as SVG
- Keyboard shortcuts: `Cmd/Ctrl + +/-/0` for zoom

### Database Setup

**Prerequisites**: PostgreSQL 16+, Node.js 18+

```bash
# Create database (if not exists)
createdb berth-managerment

# From project root, install dependencies
npm install

# Run TypeORM migrations
npm run db:migrate

# Seed development data (optional)
npm run db:seed

# Verify setup
npm run db:test
```

**Environment Variables** (create `.env` in project root):

```
DB_HOST=localhost
DB_PORT=5433
DB_USER=berth_admin
DB_PASSWORD=berth_dev_password
DB_NAME=berth_managerment
DB_SSL=false
NODE_ENV=development
```

## Schema Overview

### Core Tables (10)

1. **organizations**: Multi-tenant root entity
   - 3 types: `warehouse_operator`, `transport_company`, `shipper`
   - Root of data isolation

2. **warehouses**: Physical warehouse locations
   - Belongs to organization
   - Has multiple berths
   - Configurable via `warehouse_settings`

3. **berths**: Loading dock berths/bays
   - Belongs to warehouse
   - Status: `available`, `occupied`, `maintenance`
   - Supports multiple vehicle types

4. **users**: System users
   - 7 roles: `super_admin`, `org_admin`, `warehouse_manager`, `warehouse_staff`, `transport_admin`, `driver`, `shipper`
   - Multi-warehouse access support

5. **transport_companies**: Trucking companies
   - Performance metrics (on-time rate, no-show rate)

6. **drivers**: Truck drivers
   - Belongs to transport company
   - Vehicle info

7. **reservations**: Core booking table (PARTITIONED)
   - 6 main status states
   - Tracks entire workflow: gate → berth → work → departure
   - Monthly partitions for performance
   - WMS integration fields

8. **berth_events**: Audit trail
   - All events logged (ANPR scans, manual overrides, etc.)
   - JSONB metadata for flexibility

9. **warehouse_settings**: Per-warehouse configuration
   - Booking rules
   - Time slot settings
   - Check-in tolerances
   - Notification preferences
   - Hardware flags

10. **daily_berth_metrics**: Materialized view
    - Aggregated analytics
    - Refreshed every 15 minutes
    - Query optimization

## Key Features

### 1. Multi-Tenant Architecture

**Row-Level Security (RLS)** ensures complete data isolation:

```sql
-- Enable RLS
ALTER TABLE reservations ENABLE ROW LEVEL SECURITY;

-- Policy: Users only see their org's data
CREATE POLICY org_isolation ON reservations
  FOR ALL
  USING (org_id = current_setting('app.current_org_id')::uuid);
```

**Middleware** sets org context per request:

```typescript
await db.query('SET LOCAL app.current_org_id = $1', [user.org_id]);
```

### 2. Partitioning

**Reservations** table partitioned monthly for performance:

```sql
CREATE TABLE reservations_2025_11 PARTITION OF reservations
  FOR VALUES FROM ('2025-11-01') TO ('2025-12-01');
```

Benefits:

- Faster queries (smaller table scans)
- Easier archival (drop old partitions)
- Better vacuum/analyze performance

### 3. Indexing Strategy

8 key indexes for query optimization:

```sql
-- Multi-column index for common query pattern
CREATE INDEX idx_reservations_warehouse_date
  ON reservations(warehouse_id, scheduled_date);

-- Status filtering
CREATE INDEX idx_reservations_status ON reservations(status);

-- RLS optimization
CREATE INDEX idx_reservations_org_id ON reservations(org_id);

-- Event lookups
CREATE INDEX idx_berth_events_reservation ON berth_events(reservation_id);
CREATE INDEX idx_berth_events_timestamp ON berth_events(timestamp);

-- User lookups
CREATE INDEX idx_users_org_id ON users(org_id);
CREATE INDEX idx_users_email ON users(email);
```

### 4. JSONB Fields

Flexible schema for:

- `cargo_details`: Custom cargo attributes
- `berth_events.metadata`: Event-specific data (camera IDs, plate images, etc.)

```sql
-- Query JSONB
SELECT * FROM reservations
WHERE cargo_details->>'fragile' = 'true';

-- Index JSONB
CREATE INDEX idx_cargo_fragile
  ON reservations ((cargo_details->>'fragile'));
```

### 5. Materialized Views

**daily_berth_metrics** for fast analytics:

```sql
CREATE MATERIALIZED VIEW daily_berth_metrics AS
SELECT
  warehouse_id,
  DATE(scheduled_date) AS date,
  berth_id,
  COUNT(*) AS total_reservations,
  AVG(EXTRACT(EPOCH FROM (work_start_time - gate_arrival_time))/60) AS avg_wait_minutes,
  AVG(EXTRACT(EPOCH FROM (work_end_time - work_start_time))/60) AS avg_work_minutes
FROM reservations
WHERE gate_arrival_time IS NOT NULL
GROUP BY warehouse_id, DATE(scheduled_date), berth_id;

-- Unique index for CONCURRENTLY refresh
CREATE UNIQUE INDEX ON daily_berth_metrics (warehouse_id, date, berth_id);
```

**Refresh strategy** (cron job every 15 min):

```typescript
@Cron('*/15 * * * *')
async refreshMetrics() {
  await db.query('REFRESH MATERIALIZED VIEW CONCURRENTLY daily_berth_metrics');
}
```

## Reservation Status Flow

```
scheduled
    ↓
arrived_at_gate (gate_arrival_time)
    ↓
at_berth (berth_arrival_time)
    ↓
work_in_progress (work_start_time)
    ↓
work_completed (work_end_time)
    ↓
departed (departure_time)

Alternative paths:
- cancelled (anytime)
- no_show (if didn't arrive)
```

## Data Retention Policy

- **Reservations**: Keep 2 years, archive older to S3/Glacier
- **Berth Events**: Keep 1 year, archive older
- **Audit Logs**: Keep 90 days
- **Analytics (materialized views)**: Keep aggregated data forever

## Performance Considerations

### Query Optimization

**DO**:

- Use the multi-column indexes
- Filter by `warehouse_id` first (partition key)
- Use date ranges for historical queries
- Query materialized views for analytics

**DON'T**:

- Avoid `SELECT *` on large tables
- Don't query across too many partitions
- Avoid unindexed JSONB queries

### Connection Pooling

- Max connections: 100 (adjust per load)
- Pool size: 20-30 connections per app instance
- Use PgBouncer for connection pooling at scale

## Migrations

### Phase 02 Implementation

**4 Core Migrations** (in execution order):

1. **`1734600000000-create-core-tables.ts`**: Core entities
   - Organizations, Warehouses, Berths
   - Users, TransportCompanies, Drivers
   - WarehouseSettings, ApprovalRequests
   - Establishes foreign key relationships

2. **`1734600100000-create-reservations-partitioned.ts`**: Partitioned reservations table
   - Monthly partitions by scheduled_date
   - Creates 12 months ahead of partitions
   - Indexes for query optimization
   - Composite primary key (id, scheduled_date)

3. **`1734600200000-enable-rls.ts`**: Row-Level Security policies
   - Enables RLS on sensitive tables
   - Organization isolation policies
   - Warehouse/Berth access controls

4. **`1734600300000-create-analytics-views.ts`**: Materialized views
   - `daily_berth_metrics` for analytics queries
   - Unique indexes for concurrent refresh
   - Performance-optimized aggregations

### TypeORM Integration

**Module Configuration** (`database.module.ts`):

```typescript
TypeOrmModule.forRootAsync({
  imports: [ConfigModule],
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    type: 'postgres',
    host: config.get('DB_HOST', 'localhost'),
    port: config.get<number>('DB_PORT', 5433),
    username: config.get('DB_USER'),
    password: config.get('DB_PASSWORD'),
    database: config.get('DB_NAME'),
    entities: [__dirname + '/entities/*.entity{.ts,.js}'],
    migrations: [__dirname + '/migrations/*{.ts,.js}'],
    synchronize: false, // Always use migrations
    logging: config.get('NODE_ENV') === 'development',
  }),
});
```

**Data Source** (`data-source.ts`):

```typescript
export const AppDataSource = new DataSource({
  type: 'postgres',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5433', 10),
  username: process.env.DB_USER || 'berth_admin',
  password: process.env.DB_PASSWORD || 'berth_dev_password',
  database: process.env.DB_NAME || 'berth_managerment',
  entities: [
    Organization,
    Warehouse,
    WarehouseSettings,
    Berth,
    User,
    TransportCompany,
    Driver,
    Reservation,
    BerthEvent,
    ApprovalRequest,
  ],
  migrations: [
    CreateCoreTables1734600000000,
    CreateReservationsPartitioned1734600100000,
    EnableRLS1734600200000,
    CreateAnalyticsViews1734600300000,
  ],
  synchronize: false,
  logging: process.env.NODE_ENV === 'development',
});
```

### Running Migrations

```bash
# Run pending migrations
npm run db:migrate

# Revert last migration
npm run db:revert

# Generate migration from entity changes
npm run typeorm migration:generate -- -n MigrationName
```

## Backup Strategy

### Daily Backups

```bash
# Full backup
pg_dump berth-managerment | gzip > backup_$(date +%Y%m%d).sql.gz

# Upload to S3
aws s3 cp backup_$(date +%Y%m%d).sql.gz s3://berth-managerment-backups/
```

### Point-in-Time Recovery (PITR)

Enable WAL archiving:

```ini
# postgresql.conf
wal_level = replica
archive_mode = on
archive_command = 'cp %p /path/to/archive/%f'
```

## Monitoring Queries

### Table Sizes

```sql
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### Index Usage

```sql
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan,
  idx_tup_read,
  idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;
```

### Slow Queries

```sql
-- Enable pg_stat_statements extension
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Top 10 slowest queries
SELECT
  query,
  calls,
  total_exec_time,
  mean_exec_time,
  max_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

## Security Checklist

- [x] RLS enabled on sensitive tables
- [x] All passwords hashed (bcrypt)
- [x] Parameterized queries (prevent SQL injection)
- [x] Audit trail (`berth_events`)
- [x] Connection SSL enforced
- [x] Database in private subnet
- [x] Regular backups (daily + PITR)
- [x] Read replicas for analytics queries

## Entity Definitions

All entities are defined as TypeORM classes in `apps/api/src/database/entities/`:

### Base Entity

All entities extend `BaseEntity` providing:

- `id: UUID` (Primary Key)
- `created_at: Date`
- `updated_at: Date`

### Key Entities

**Organization** (Multi-tenant root)

- Types: `warehouse_operator`, `transport_company`, `shipper`
- Required for data isolation and org-scoped queries
- Subdomain for multi-tenant routing

**Warehouse**

- Per-organization locations
- Timezone-aware for scheduling
- Related to WarehouseSettings for configuration

**Berth**

- Specific loading docks/bays
- Temperature zones: ambient, chilled, frozen
- Vehicle type support (4t, 10t, container)
- Sort order for UI display

**Reservation** (Partitioned)

- Core booking entity
- Composite primary key: (id, scheduled_date)
- Monthly partitions for performance
- Status flow: scheduled → arrived_at_gate → at_berth → work_in_progress → work_completed → departed
- JSONB cargo_details for flexible attributes

**User**

- 7 roles: super_admin, org_admin, warehouse_manager, warehouse_staff, transport_admin, driver, shipper
- Multi-warehouse access via warehouse_ids array
- Last login tracking

**TransportCompany**

- Performance metrics (on_time_rate, no_show_rate)
- Contact and company details

**Driver**

- Vehicle information (plate, type)
- Associated with TransportCompany
- License and certification fields

**BerthEvent** (Audit Trail)

- All status transitions logged
- JSONB metadata for event-specific data
- Event types: gate_arrival, berth_arrival, work_start, work_end, departure, anpr_scan, manual_override

**WarehouseSettings** (Configuration)

- Per-warehouse business rules
- Booking constraints
- Time slot configuration
- Hardware capability flags

**ApprovalRequest** (Future)

- Reserved for approval workflows in Phase 03+

## Development Seed Data

Run `npm run db:seed` to populate test data:

**Organizations**:

- Tokyo Logistics Corp (warehouse_operator)

**Warehouses**:

- Tokyo DC (TKY-DC1) in Asia/Tokyo timezone

**Berths** (5 test berths):

- Berth 1-2: ambient temperature
- Berth 3: chilled (5C)
- Berth 4: frozen (-18C)
- Berth 5: ambient

**Users**:

- superadmin@berth-managerment.com (super_admin, password: Admin123!)
- warehouse.manager@tokyo-logistics.com (warehouse_manager)
- warehouse.staff@tokyo-logistics.com (warehouse_staff)
- transport.admin@tokyo-logistics.com (transport_admin)
- driver@tokyo-logistics.com (driver)

**TransportCompanies**:

- Sample trucking company with default metrics

**Drivers**:

- Sample drivers assigned to transport company

## Testing

### RLS & Partitioning Tests

Run `npm run db:test` to verify:

```bash
npm run db:test
# Tests organization isolation
# Validates partition assignment
# Verifies metadata integrity
```

## Phase 03+ Roadmap

1. **API Integration** (Phase 03)
   - REST endpoints for CRUD operations
   - WebSocket for real-time updates
   - GraphQL layer (optional)

2. **Advanced Features**
   - Automatic partition creation
   - Archived data archival to S3
   - Read replicas for analytics

3. **Compliance & Monitoring**
   - Audit logging enhancements
   - Compliance reports
   - Performance baselines

## Resources

- [PostgreSQL 16 Documentation](https://www.postgresql.org/docs/16/)
- [Row-Level Security](https://www.postgresql.org/docs/16/ddl-rowsecurity.html)
- [Table Partitioning](https://www.postgresql.org/docs/16/ddl-partitioning.html)
- [Materialized Views](https://www.postgresql.org/docs/16/rules-materializedviews.html)
- [JSONB Indexing](https://www.postgresql.org/docs/16/datatype-json.html)
