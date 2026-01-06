# Database Quick Reference Guide

Fast lookup for common database operations during development.

## Entity Relationships

```
Organization (root)
├── Warehouse (per-org)
│   ├── Berth (per-warehouse)
│   ├── WarehouseSettings (1:1)
│   └── Reservation (many)
│       ├── BerthEvent (audit trail)
│       ├── TransportCompany (ref)
│       └── Driver (ref)
├── User (per-org)
└── Warehouse (second org)

TransportCompany
└── Driver (many)
```

## Table Sizes & Query Patterns

| Table               | Partition         | Primary Key          | Key Index                       |
| ------------------- | ----------------- | -------------------- | ------------------------------- |
| organizations       | N/A               | id                   | idx_org_subdomain               |
| warehouses          | N/A               | id                   | idx_wh_org                      |
| berths              | N/A               | id                   | idx_berth_warehouse             |
| users               | N/A               | id                   | idx_users_email                 |
| reservations        | monthly (YYYY_MM) | (id, scheduled_date) | idx_reservations_warehouse_date |
| berth_events        | N/A               | id                   | idx_berth_events_reservation    |
| warehouse_settings  | N/A               | id                   | 1:1 warehouse_id                |
| transport_companies | N/A               | id                   | N/A                             |
| drivers             | N/A               | id                   | company_id                      |
| approval_requests   | N/A               | id                   | N/A                             |

## Common Queries

### List Reservations for Warehouse on Date

```typescript
// TypeORM QueryBuilder (recommended)
const reservations = await dataSource
  .createQueryBuilder('reservation', 'r')
  .where('r.warehouse_id = :warehouseId', { warehouseId })
  .andWhere('r.scheduled_date = :date', { date })
  .orderBy('r.scheduled_start_time', 'ASC')
  .getMany();

// Raw SQL (if needed)
SELECT * FROM reservations
WHERE warehouse_id = $1
  AND scheduled_date = $2
ORDER BY scheduled_start_time;
```

**Uses Index**: `idx_reservations_warehouse_date` ✓

### Get Berth Status at Specific Time

```sql
SELECT
  b.id,
  b.name,
  b.status,
  (SELECT status FROM reservations
   WHERE berth_id = b.id
   AND scheduled_date = $2
   AND scheduled_start_time <= $3
   AND scheduled_end_time > $3
   LIMIT 1) AS current_status
FROM berths b
WHERE b.warehouse_id = $1
ORDER BY b.sort_order;
```

### Get Audit Trail for Reservation

```typescript
const events = await dataSource
  .createQueryBuilder('event', 'e')
  .relation(BerthEvent, 'reservation')
  .of(reservationId)
  .loadMany();

// Or with timestamps
const events = await dataSource.query(
  `SELECT * FROM berth_events
     WHERE reservation_id = $1
     ORDER BY timestamp DESC`,
  [reservationId],
);
```

**Uses Index**: `idx_berth_events_reservation` ✓

### Calculate Berth Utilization (Daily)

```sql
SELECT
  warehouse_id,
  berth_id,
  DATE(scheduled_date) AS date,
  COUNT(*) AS total_reservations,
  COUNT(*) FILTER (WHERE status = 'departed') AS completed,
  COUNT(*) FILTER (WHERE status = 'no_show') AS no_shows,
  AVG(EXTRACT(EPOCH FROM (work_end_time - work_start_time))/60) AS avg_work_minutes
FROM reservations
WHERE warehouse_id = $1
  AND scheduled_date::date = $2
GROUP BY warehouse_id, berth_id, DATE(scheduled_date);

-- Or use materialized view (faster)
SELECT * FROM daily_berth_metrics
WHERE warehouse_id = $1
  AND date = $2;
```

**Performance**: Materialized view query ~100x faster for analytics

## Partition Management

### List Current Partitions

```sql
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE tablename LIKE 'reservations%'
ORDER BY tablename;
```

### Create New Partition (Manual)

```sql
CREATE TABLE reservations_2026_01 PARTITION OF reservations
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

### Monitor Partition Distribution

```sql
SELECT
  DATE(scheduled_date) AS date,
  COUNT(*) AS count,
  pg_size_pretty(pg_total_relation_size('reservations')) AS table_size
FROM reservations
WHERE scheduled_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY DATE(scheduled_date)
ORDER BY date DESC;
```

## RLS (Row-Level Security)

### Verify RLS Status

```sql
-- Check if RLS is enabled
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;

-- List active policies
SELECT schemaname, tablename, policyname
FROM pg_policies
ORDER BY tablename;
```

### Test RLS as Different Org

```typescript
// In code: set org context before query
await dataSource.query('SET LOCAL app.current_org_id = $1', [orgId]);

const reservations = await dataSource.getRepository(Reservation).find();
// Will only return this org's data
```

## Performance Tuning

### Check Index Usage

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
  AND tablename LIKE 'reservations%'
ORDER BY idx_scan DESC;
```

### Find Unused Indexes

```sql
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
  AND idx_scan = 0
  AND indexname NOT LIKE 'pg_toast%'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### Analyze Table Performance

```sql
ANALYZE reservations;

EXPLAIN ANALYZE
SELECT * FROM reservations
WHERE warehouse_id = 'xxxx'
  AND scheduled_date >= '2025-12-20'
  AND scheduled_date < '2025-12-21'
ORDER BY scheduled_start_time;
```

## Data Insertion Patterns

### Insert Reservation with Minimal Fields

```typescript
const reservation = await dataSource
  .createQueryBuilder()
  .insert()
  .into(Reservation)
  .values({
    id: crypto.randomUUID(),
    scheduled_date: new Date('2025-12-20'),
    reservation_number: 'RES-2025-001',
    org_id: orgId,
    warehouse_id: warehouseId,
    reservation_type: 'inbound',
    scheduled_start_time: '08:00',
    scheduled_end_time: '10:00',
    status: ReservationStatus.Scheduled,
    created_by: userId,
  })
  .returning('*')
  .execute();
```

### Bulk Insert Berth Events

```typescript
const events = [
  {
    id: crypto.randomUUID(),
    reservation_id: reservationId,
    event_type: 'gate_arrival',
    timestamp: new Date(),
    metadata: { plate_number: 'ABC-1234' },
  },
  // ... more events
];

await dataSource.createQueryBuilder().insert().into(BerthEvent).values(events).orIgnore().execute();
```

## Type Definitions

### Reservation Status Enum

```typescript
export enum ReservationStatus {
  Scheduled = 'scheduled',
  ArrivedAtGate = 'arrived_at_gate',
  AtBerth = 'at_berth',
  WorkInProgress = 'work_in_progress',
  WorkCompleted = 'work_completed',
  Departed = 'departed',
  Cancelled = 'cancelled',
  NoShow = 'no_show',
}
```

### User Roles

```typescript
type UserRole =
  | 'super_admin'
  | 'org_admin'
  | 'warehouse_manager'
  | 'warehouse_staff'
  | 'transport_admin'
  | 'driver'
  | 'shipper';
```

### Temperature Zones

```typescript
type TemperatureZone =
  | 'ambient' // Room temperature
  | 'chilled' // 0-10°C
  | 'frozen'; // Below -15°C
```

## Troubleshooting

### "Permission Denied" Error

```
Error: permission denied for schema public
```

**Solution**: RLS policy is blocking the query. Ensure middleware sets `app.current_org_id`:

```typescript
await dataSource.query('SET LOCAL app.current_org_id = $1', [user.org_id]);
```

### Partition Not Getting Data

```
Rows inserted but not showing in partition
```

**Solution**: Ensure `scheduled_date` matches partition range:

```sql
-- Verify partition exists
SELECT * FROM pg_tables WHERE tablename = 'reservations_2025_12';

-- Insert with correct date
INSERT INTO reservations (id, scheduled_date, ...)
VALUES (gen_random_uuid(), '2025-12-20', ...);
```

### Slow Materialized View Refresh

```
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_berth_metrics;
-- Timeout: statement timeout
```

**Solution**: Filter to recent data in the view or increase timeout:

```sql
SET statement_timeout = '60s';
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_berth_metrics;
```

## Development Commands

```bash
# Setup
npm install
npm run db:migrate
npm run db:seed

# Development
npm run db:test
npm run typeorm migration:generate -- -n FeatureName

# Maintenance
npm run db:revert          # Revert last migration
npm run db:migrate         # Run pending migrations
psql -d berth_managerment  # Direct database access
```

## Connection Strings

**Development**:

```
postgresql://berth_admin:berth_dev_password@localhost:5433/berth_managerment
```

**From TypeORM DataSource**:

```typescript
import { AppDataSource } from '@db/data-source';
await AppDataSource.initialize();
```

## Useful SQL Snippets

### Refresh Analytics (Manual)

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_berth_metrics;
```

### Check Table Sizes

```sql
SELECT tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename))
FROM pg_tables WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### List All Indexes

```sql
SELECT schemaname, tablename, indexname, indexdef
FROM pg_indexes WHERE schemaname = 'public'
ORDER BY tablename;
```

### Find Missing Indexes

```sql
-- Columns in WHERE/JOIN often
SELECT attname, n_distinct FROM pg_stats
WHERE schemaname = 'public' AND tablename = 'reservations'
ORDER BY n_distinct DESC LIMIT 10;
```

---

**Last Updated**: 2025-12-20
**Quick Links**: [README](README.md) | [Phase 02 Implementation](phase-02-implementation.md)
