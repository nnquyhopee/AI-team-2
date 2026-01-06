# Codebase Summary - Updated

**Project**: Berth Management System
**Version**: Phase 4 (Reservations & Operations) + Frontend MSW Infrastructure
**Last Updated**: December 31, 2024

---

## Executive Summary

The Berth Management System is a multi-tenant SaaS platform built as a monorepo with pnpm workspaces. Current implementation spans:

- **Backend (NestJS)**: 9K LOC, 7 modules complete (Auth, Multi-tenancy, Organization, Warehouse, Berth, Reservation validation, Reservation number generation)
- **Frontend (React 18)**: 61K LOC with 15+ feature components, Material-UI v7 design system, and comprehensive MSW mock infrastructure
- **Shared Package**: 200 LOC with 7 enums, 3 interfaces, and 40+ constants
- **Database**: PostgreSQL 16 with 11 entities, 4 migrations, RLS policies, and partitioned reservation tables

---

## Monorepo Statistics

```
Total Files: 268 files
Total Tokens: 209,015 tokens
Total Chars: 866,313 chars
```

### Lines of Code (Estimate)

- **Frontend (apps/web)**: ~61,000 LOC
- **Backend (apps/api)**: ~9,000 LOC
- **Shared Package**: ~200 LOC
- **Documentation**: ~25,000 LOC
- **Plans & Analysis**: ~34,000 LOC

---

## Frontend Implementation (Phase 4)

### Components Inventory

**Layout Components** (Complete)

- AppLayout.tsx - Main container with sidebar
- Header.tsx - Top navigation with user menu
- Sidebar.tsx - Collapsible navigation drawer
- NavItem.tsx - Navigation menu items

**Auth Module** (Complete)

- LoginPage, RegisterPage, ForgotPasswordPage
- LoginForm, RegisterForm, ForgotPasswordForm
- useAuth hook
- auth.api.ts - Authentication API client
- auth.store.ts - Zustand authentication state

**Dashboard Module** (Complete)

- DashboardPage - Main dashboard
- StatCard, BerthStatusGrid, TodayReservations, ActivityFeed
- useDashboard hooks (4 total)
- dashboard.api.ts with 4 endpoints

**Reservations Module** (Phase 4 - In Progress)

- ReservationsPage - Main listing
- CreateReservationPage, EditReservationPage
- ReservationDetailPage, ReservationCalendarPage
- ReservationCard, ReservationForm
- ReservationFilters, ReservationList
- ReservationConfirmation, ReservationQuickView
- ReservationTimeline, ReservationQrCode
- StatusActions - Workflow actions
- ApprovalQueue - Admin approval interface
- useReservations, useReservationMutations hooks
- reservations.api.ts with full CRUD endpoints

**Operations Module** (Phase 4 - In Progress)

- OperationsPage - Operations dashboard
- CheckInHistory - Historical records
- QuickCheckIn - Fast check-in form
- QrScanner - QR code scanning
- WaitingArea - Waiting vehicles
- BerthAssignment - Berth selection
- CargoTracking - Cargo monitoring
- DriverWaitingRedirect - Driver flow management
- WorkCoordination - Team coordination
- WorkerTasks - Staff task management
- BolSigning - Digital BOL signing
- OutboundLoading - Outbound processing
- useOperations hook
- operations.api.ts

### Design System

- Material-UI v7 with light/dark modes
- Custom palette with domain-specific colors:
  - 7 reservation statuses
  - 3 temperature zones
  - 4 berth statuses
- Typography system with 8 variants
- Spacing tokens (7 levels) + breakpoints
- Component overrides for consistent styling
- WCAG 2.1 AA accessibility compliance

### MSW Mock Infrastructure (Complete)

**Database**

- In-memory MockDatabase with 6 entities
- localStorage persistence (Phase 3.1)
- Entity factories for test data
- Seed data: 2 organizations, 5 users, 2 warehouses, 16 berths, 13+ reservations

**Handlers**

- Auth handlers (login, register, refresh, me)
- Dashboard handlers (4 endpoints)
- Admin handlers (5 endpoints - approve, reject, suspend, reset)
- Reservations handlers (CRUD operations)
- Operations handlers (check-in/out)

**Utilities**

- Response formatters (success, error, paginated, validation)
- Pagination helpers
- Network delay simulation (fast/normal/slow)
- Persistence utilities (withPersist, initializeMockDb)

---

## Backend Implementation (Phase 03-04)

### Modules Structure

**Auth Module** (Complete - Phase 03)

- 26 files total
- Strategies: JWT, Local
- Guards: JwtAuth, LocalAuth, Roles, Permissions
- Decorators: @Public, @CurrentUser, @RequireRoles, @RequirePermissions
- RBAC: 7 roles with 17 permissions
- Endpoints: login, register, refresh, me, logout

**Common Module** (Complete - Phase 03-04)

- TenantContextService - Multi-tenant isolation
- TenantContextInterceptor - Request handling
- FileUploadService - S3/MinIO integration
- Validators - Custom validators

**Organization Module** (Complete - Phase 04-01)

- CRUD operations
- Organization-level settings
- Workspace management

**Warehouse Module** (Complete - Phase 04-02)

- Warehouse CRUD
- Settings configuration
- Multi-warehouse support
- RLS-based isolation

**Berth Module** (Complete - Phase 04-03)

- Berth management (CRUD)
- Status tracking (Available, Occupied, Reserved, Maintenance, Blocked)
- Temperature zone support
- Berth capacity management

**Reservation Module** (In Progress - Phase 04-04)

- ReservationValidationService
- ReservationNumberService
- Reservation CRUD (planned)
- Workflow management (planned)

---

## Database Schema

### 11 Core Entities

1. **Organization** - Multi-tenant container
2. **Warehouse** - Physical locations
3. **WarehouseSettings** - Configuration
4. **Berth** - Loading docks
5. **User** - Staff & admins (7 roles)
6. **Driver** - Driver profiles
7. **TransportCompany** - Logistics companies
8. **Reservation** - Bookings (partitioned by date)
9. **BerthEvent** - Audit history
10. **ApprovalRequest** - Workflow approvals
11. **BaseEntity** - Abstract base with timestamps

### Security & Scale

- Row-Level Security (RLS) policies
- Organization-based isolation
- Partitioned reservation tables (monthly)
- Bcrypt password hashing (12 rounds)
- JWT tokens (1hr access, 7d refresh)

---

## Development Stack

### Frontend

- React 18 + TypeScript 5.4
- TanStack Router v1 (client-side routing)
- TanStack Query v4 (server state management)
- Zustand (client state)
- Material-UI v7 (component library)
- MSW v2 (API mocking)
- Vite 5 (build tool)
- i18next (English, Japanese)

### Backend

- NestJS 10.3 + Express 5
- TypeORM 0.3 + PostgreSQL 16
- Passport.js (JWT, Local strategies)
- bcrypt (password hashing)
- AWS SDK v3 (S3 integration)
- nestjs-cls (multi-tenant context)
- Jest (testing)

### Infrastructure

- Docker (PostgreSQL, Redis, MinIO)
- pnpm 9.15 (package manager)
- Node.js 20.0+
- GitHub Actions (CI/CD)
- Husky + lint-staged (pre-commit hooks)

---

## Key Features Implemented

### Phase 3.1 (Stateful MSW Persistence)

- localStorage-based mock database restoration
- Admin user management workflow
- Approval/rejection/suspension capabilities
- Database reset utility
- Persistence across page refreshes

### Phase 4 (Reservations & Operations)

- Reservation form builder with validation
- Calendar and timeline views
- QR code generation and scanning
- Approval queue interface
- Operations check-in/out flow
- Cargo tracking and BOL signing
- Berth assignment UI
- Waiting area management

---

## Phase Status Summary

**Complete (40% of roadmap)**

- Phase 01: Project Initialization
- Phase 02: Database Foundation
- Phase 03: Auth & Multi-tenancy (5 sub-phases)
- Phase 03.1: Stateful MSW Persistence

**In Progress (30% estimated)**

- Phase 04: Reservations & Operations (15+ components, APIs)

**Planned (30%)**

- Phase 05-11: Real-time, Analytics, Testing, Deployment

---

## Unresolved Questions

1. **WebSocket Integration Timeline**: When should Socket.io real-time updates be integrated? Currently scheduled for Phase 5.

2. **Analytics Module Priority**: Should analytics dashboard be prioritized before or after complete operations module?

3. **Mobile App**: Is native mobile app (React Native) planned? Currently frontend assumes web-only.

4. **Payment Integration**: When should Polar/SePay payment integration begin? Not yet scheduled.

5. **Background Jobs**: Should BullMQ job queue setup begin during Phase 4 or Phase 5?
