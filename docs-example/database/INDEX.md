# Database Documentation Index

Complete documentation for the berth-managerment PostgreSQL 16 database architecture.

**Last Updated**: 2025-12-20
**Phase**: 02 - Database Foundation (Complete)

---

## Documentation Files

### README.md (564 lines)

**Main reference document for all database topics**

Entry point with comprehensive overview of:

- Quick start setup and configuration
- Schema overview with 10 core tables
- Key features (multi-tenancy, partitioning, RLS, JSONB, materialized views)
- Reservation status flow and data retention policy
- Performance optimization strategies
- Backup and recovery procedures
- Monitoring and security checklist
- Entity definitions and development seed data
- Testing procedures
- Future roadmap

**Read this first**: Overview of everything
**Best for**: Project managers, architects, integration

### phase-02-implementation.md (772 lines)

**Technical deep-dive into implementation details**

Complete implementation guide covering:

- File structure breakdown (entities, migrations, seeds)
- Detailed entity descriptions (Organization, Warehouse, Berth, Reservation, User, etc.)
- All 10 entity definitions with TypeORM code
- 4 migration sequence and SQL examples
- NestJS module configuration
- Development seed data specifications
- Testing and validation procedures
- Environment configuration requirements
- PostgreSQL setup instructions
- Migration runners and reversion
- Monitoring and maintenance operations
- Security considerations and performance analysis
- Phase 03+ integration points

**Read this for**: Implementation understanding, troubleshooting, deep context

**Best for**: Backend developers, architects, DevOps engineers

### QUICK-REFERENCE.md (430 lines)

**Fast lookup guide for daily development**

Quick reference for:

- Entity relationship diagram (text format)
- Table sizes and query patterns
- 10+ common SQL and TypeORM queries
- Partition management operations
- RLS verification and testing procedures
- Performance tuning SQL snippets
- Data insertion patterns
- TypeScript type definitions and enums
- Troubleshooting section with solutions
- Development commands
- Useful SQL snippets for monitoring

**Read this for**: Common operations, quick answers

**Best for**: Developers implementing features, daily database work

### erd.html

**Interactive Entity-Relationship Diagram**

Visual representation of:

- All 10 entities and their relationships
- Primary and foreign keys
- One-to-many relationships
- Data types and constraints

**Features**:

- Zoom controls (Cmd/Ctrl +/-/0)
- Three view modes (full, core tables only, analytics layer)
- Download as SVG
- Interactive navigation

**Best for**: Visual learners, presentations, architecture discussions

---

## Navigation by Use Case

### "I'm New to This Project"

1. Start: [README.md](README.md) - Overview section
2. Then: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Entity relationships
3. Reference: [phase-02-implementation.md](phase-02-implementation.md) - Detailed context

### "I Need to Query Data"

1. Quick: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Common queries section
2. Details: [README.md](README.md) - Performance considerations
3. Deep: [phase-02-implementation.md](phase-02-implementation.md) - Query patterns

### "I'm Implementing a Feature"

1. Start: [README.md](README.md) - Schema overview
2. Entity: [phase-02-implementation.md](phase-02-implementation.md) - Entity definitions
3. Quick: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Data insertion patterns

### "I'm Debugging an Issue"

1. Quick: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Troubleshooting section
2. Deep: [phase-02-implementation.md](phase-02-implementation.md) - Monitoring section
3. Reference: [README.md](README.md) - Performance considerations

### "I'm Setting Up Development"

1. Start: [README.md](README.md) - Quick start section
2. Details: [phase-02-implementation.md](phase-02-implementation.md) - Configuration requirements
3. Commands: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Development commands

### "I Need Performance Tuning"

1. Quick: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Performance tuning section
2. Details: [phase-02-implementation.md](phase-02-implementation.md) - Performance characteristics
3. Reference: [README.md](README.md) - Performance considerations

### "I'm Creating Test Data"

1. Reference: [README.md](README.md) - Development seed data section
2. Details: [phase-02-implementation.md](phase-02-implementation.md) - Seed data specifications
3. Quick: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Data insertion patterns

### "I'm Adding a Column/Table"

1. Reference: [phase-02-implementation.md](phase-02-implementation.md) - Migrations section
2. Commands: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Development commands
3. Details: [README.md](README.md) - Schema overview

---

## Key Concepts

### Multi-Tenancy

Implemented via Row-Level Security (RLS) policies

- Each organization's data isolated at database level
- See: [README.md](README.md) section "Multi-Tenant Architecture"
- See: [phase-02-implementation.md](phase-02-implementation.md) section "Enable RLS"

### Partitioning

Reservations table partitioned monthly by scheduled_date

- Improves query performance for large datasets
- See: [README.md](README.md) section "Partitioning"
- See: [phase-02-implementation.md](phase-02-implementation.md) section "Partitioned Reservations"

### Analytics Layer

Materialized view for aggregated daily metrics

- Refreshed every 15 minutes
- Pre-computed metrics for dashboards
- See: [README.md](README.md) section "Materialized Views"
- See: [phase-02-implementation.md](phase-02-implementation.md) section "Analytics Views"

### TypeORM Integration

NestJS application uses TypeORM for ORM

- Entity-based schema definition
- Migration-based schema management
- See: [phase-02-implementation.md](phase-02-implementation.md) section "NestJS Module Integration"

---

## Entity Overview

| Entity            | Purpose               | Partition | RLS |
| ----------------- | --------------------- | --------- | --- |
| Organization      | Multi-tenant root     | N/A       | ✓   |
| Warehouse         | Physical locations    | N/A       | ✓   |
| Berth             | Loading docks         | N/A       | ✓   |
| User              | System users          | N/A       | N/A |
| TransportCompany  | Trucking companies    | N/A       | N/A |
| Driver            | Truck drivers         | N/A       | N/A |
| Reservation       | Core bookings         | Monthly   | ✓   |
| BerthEvent        | Audit trail           | N/A       | N/A |
| WarehouseSettings | Configuration         | N/A       | N/A |
| ApprovalRequest   | Reserved for Phase 03 | N/A       | N/A |

See: [phase-02-implementation.md](phase-02-implementation.md) for detailed entity definitions

---

## Common Tasks

### Run Migrations

```bash
npm run db:migrate
```

See: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - "Running Migrations" or
[phase-02-implementation.md](phase-02-implementation.md) - "Running Migrations"

### Seed Development Data

```bash
npm run db:seed
```

See: [README.md](README.md) - "Database Setup"

### Test RLS & Partitions

```bash
npm run db:test
```

See: [README.md](README.md) - "Testing" section

### Query Reservations

See: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - "Common Queries" section

### Monitor Performance

See: [README.md](README.md) - "Monitoring Queries" section

### Troubleshoot Issues

See: [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - "Troubleshooting" section

---

## Maintenance Schedule

| Task                  | Frequency    | Reference                                                       |
| --------------------- | ------------ | --------------------------------------------------------------- |
| Refresh analytics     | Every 15 min | [README.md](README.md) - Materialized Views                     |
| Monitor slow queries  | Weekly       | [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Performance Tuning   |
| Create new partitions | Monthly      | [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Partition Management |
| Backup database       | Daily        | [README.md](README.md) - Backup Strategy                        |
| Review index usage    | Monthly      | [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Check Index Usage    |
| Archive old data      | Quarterly    | [README.md](README.md) - Data Retention                         |

---

## Phase Timeline

- **Phase 01**: Project initialization
- **Phase 02**: Database Foundation ← **You are here**
  - 10 entities implemented
  - 4 migrations complete
  - RLS enabled
  - Partitioning configured
  - Seed data ready
- **Phase 03**: API Integration (planned)
- **Phase 04**: Advanced Features (planned)
- **Phase 05+**: Scaling & Monitoring (planned)

See: [phase-02-implementation.md](phase-02-implementation.md) - "Phase 03 Integration Points"

---

## External References

- [PostgreSQL 16 Documentation](https://www.postgresql.org/docs/16/)
- [TypeORM Documentation](https://typeorm.io)
- [NestJS Database](https://docs.nestjs.com/techniques/database)
- [PostgreSQL Row-Level Security](https://www.postgresql.org/docs/16/ddl-rowsecurity.html)
- [PostgreSQL Partitioning](https://www.postgresql.org/docs/16/ddl-partitioning.html)

---

## Document Status

| Document                   | Status   | Last Updated | Lines | Completeness |
| -------------------------- | -------- | ------------ | ----- | ------------ |
| README.md                  | Complete | 2025-12-20   | 564   | 100%         |
| phase-02-implementation.md | Complete | 2025-12-20   | 772   | 100%         |
| QUICK-REFERENCE.md         | Complete | 2025-12-20   | 430   | 100%         |
| erd.html                   | Current  | 2025-12-19   | N/A   | 100%         |
| INDEX.md (this file)       | Complete | 2025-12-20   | N/A   | 100%         |

**Total Documentation**: ~1,900 lines of comprehensive coverage

---

## Quick Answers

**Q: How do I set up the database?**
A: See [README.md](README.md) - "Quick Start" / "Database Setup"

**Q: How many entities are there?**
A: 10 total. See [phase-02-implementation.md](phase-02-implementation.md) - "Core Entities"

**Q: What's the reservation workflow?**
A: See [README.md](README.md) - "Reservation Status Flow"

**Q: How is data isolated between organizations?**
A: Via Row-Level Security (RLS). See [phase-02-implementation.md](phase-02-implementation.md) - "Enable RLS"

**Q: Why is the reservations table partitioned?**
A: For performance. See [README.md](README.md) - "Partitioning"

**Q: What test data is available?**
A: See [README.md](README.md) - "Development Seed Data"

**Q: How do I query for common patterns?**
A: See [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - "Common Queries"

**Q: Something's broken, where do I start?**
A: See [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - "Troubleshooting"

---

## How to Update This Documentation

1. **For Schema Changes**: Update relevant entity in [phase-02-implementation.md](phase-02-implementation.md)
2. **For Migration Changes**: Update migration section in [phase-02-implementation.md](phase-02-implementation.md)
3. **For New Queries**: Add to [QUICK-REFERENCE.md](QUICK-REFERENCE.md)
4. **For New Features**: Update [README.md](README.md) section, then reference in other docs
5. **For Architecture Changes**: Update [phase-02-implementation.md](phase-02-implementation.md), then sync with [README.md](README.md)

---

**Created**: 2025-12-20
**Maintained by**: Documentation Team
**Version**: Phase 02.0

For questions or updates, refer to the relevant document or contact the documentation team.
