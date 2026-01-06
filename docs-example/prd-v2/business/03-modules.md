# System Modules

[Back: Golden Workflow](02-golden-workflow.md) | [Index](00-index.md) | [Next: User Personas](04-user-personas.md)

---

## Module Overview

Berth Management is organized into **8 core modules**:

| #   | Module                       | Description             | Key Features                   |
| --- | ---------------------------- | ----------------------- | ------------------------------ |
| 1   | Organization & Multi-Tenancy | Multi-org SaaS platform | Org/warehouse CRUD, RLS        |
| 2   | Reservation Management       | Booking and scheduling  | Time slots, approval workflows |
| 3   | Operations Management        | Real-time operations    | Check-in/out, status tracking  |
| 4   | Analytics & Reporting        | Data insights           | KPIs, charts, exports          |
| 5   | Integration Hub              | External systems        | WMS, hardware, APIs            |
| 6   | Security & Authentication    | Access control          | JWT, RBAC, RLS                 |
| 7   | Notification Engine          | Communications          | SMS, email, in-app             |
| 8   | Configuration & Settings     | System settings         | Per-warehouse config           |

---

## Module 1: Organization & Multi-Tenancy

### Purpose

Manage organizations, warehouses, users, and multi-tenant data isolation.

### Entities

```
Organization (Tenant)
├── Warehouses (multiple)
│   ├── Berths (loading docks)
│   └── Settings (per-warehouse)
├── Users (org members)
└── Transport Company Partnerships
```

### Features

| Feature                    | Description                                |
| -------------------------- | ------------------------------------------ |
| Organization CRUD          | Create, read, update, delete organizations |
| Warehouse CRUD             | Manage multiple warehouse locations        |
| Berth configuration        | Define loading dock capacity, types        |
| User management            | Invite, assign roles, deactivate           |
| Role-based permissions     | 7 roles with different access levels       |
| Transport company profiles | Partner companies with metrics             |
| Shipper profiles           | Cargo owner accounts                       |
| Fleet management           | Vehicle and driver registry                |
| Organization branding      | Custom logos, colors                       |

### Data Isolation

- **PostgreSQL RLS**: Row-level security per organization
- **Context per request**: `SET LOCAL app.current_org_id`
- **Cross-org blocked**: Users cannot access other org data

---

## Module 2: Reservation Management

### Purpose

Handle booking lifecycle from creation to completion.

### Reservation States

```
[Draft] → [Pending] → [Confirmed] → [Arrived] → [Working] → [Completed]
                ↓           ↓            ↓
           [Rejected]  [Cancelled]  [No-Show]
```

### Features

| Feature                  | Description                             |
| ------------------------ | --------------------------------------- |
| Create reservation       | Book time slot with cargo details       |
| Time slot selection      | Available slot picker                   |
| Availability check       | Real-time berth availability            |
| **Temperature zone**     | Cold/ambient/frozen cargo types         |
| **Handling notes**       | Special instructions (fragile, hazmat)  |
| Berth assignment         | Manual or auto-assign                   |
| Calendar schedule view   | Daily/weekly schedule visualization     |
| Reservation confirmation | Manual or auto-confirm                  |
| **Approval workflow**    | Approve/reject changes/cancellations    |
| **Lead time rules**      | Advance booking requirements (24h, 48h) |
| **Peak time control**    | Limit slots during busy hours           |
| **Emergency slots**      | Reserved slots for urgent bookings      |
| **Priority control**     | High/normal/low priority levels         |
| Edit reservation         | Modify booking details                  |
| Cancel reservation       | Cancel with reason tracking             |
| Batch confirmation       | Bulk approve pending bookings           |
| Drag-drop reschedule     | Visual calendar rescheduling            |
| Waiting area management  | Queue management for late arrivals      |
| File upload              | Delivery slip, cargo documents          |
| Visual berth map         | Graphical berth layout                  |

### Booking Flow

```
1. Transport Company/Driver/Shipper initiates booking
2. Selects: Warehouse → Date → Time Slot → Berth (optional)
3. Enters: Cargo details, temperature zone, handling notes
4. Uploads: Delivery slip (PDF)
5. Submits reservation
6. System checks:
   - Lead time rule (e.g., must book 24h ahead)
   - Peak time limits (e.g., max 5 slots at 9 AM)
   - Berth availability
7. If auto-confirm → Confirmed
   If manual → Pending (awaits warehouse approval)
8. Notifications sent (SMS, email)
```

### Approval Workflow (for Changes/Cancellations)

```
Driver requests change → Warehouse Manager reviews → Approve/Reject
- Change time slot
- Change berth
- Cancel reservation (< 2h notice)

Approval includes:
- Reason for request
- Original vs. new details
- Approve/Reject buttons
- Audit trail
```

---

## Module 3: Operations Management

### Purpose

Real-time operations at the warehouse.

### Reservation Status Flow

```
Scheduled → Arrived at Gate → At Berth → Work Started → Work Completed → Departed
```

### Features

| Feature                    | Description                       |
| -------------------------- | --------------------------------- |
| QR code generation         | Unique QR per reservation         |
| QR check-in (driver)       | Self-service arrival scan         |
| Manual check-in (staff)    | Staff-assisted check-in           |
| **ANPR check-in**          | Automatic plate recognition       |
| **Handheld terminal**      | Portable device check-in          |
| Realtime dashboard         | Live berth status view            |
| WebSocket updates          | Instant status changes            |
| Work start/end tracking    | Duration logging                  |
| Gate arrival logging       | Timestamp recording               |
| Departure logging          | Exit timestamp                    |
| Status tracking (6 states) | Complete lifecycle                |
| Cargo status tracking      | Loading/unloading progress        |
| **Inspection step**        | Cargo inspection before departure |
| Late arrival handling      | Grace period management           |
| No-show auto-cancel        | Automatic cancellation            |
| Task assignment (workers)  | Forklift operator dispatch        |
| Exception reporting        | Damage, delays reporting          |
| Photo upload (cargo)       | Visual documentation              |
| Offline queue (IndexedDB)  | Work without network              |
| **Digital signage**        | LED display integration           |
| **Voice guidance**         | Audio directions to berth         |

### Hardware Integration Points

| Hardware              | Purpose                     | Integration      |
| --------------------- | --------------------------- | ---------------- |
| **ANPR Camera**       | Automatic plate recognition | REST API webhook |
| **Gate Barrier**      | Entry/exit control          | REST API command |
| **LED Display**       | Driver directions           | REST API text    |
| **Digital Signage**   | Queue status display        | REST API data    |
| **Handheld Terminal** | Mobile check-in             | PWA app          |

---

## Module 4: Analytics & Reporting

### Purpose

Data-driven insights for optimization.

### Key Metrics

| Metric            | Description                    | Target          |
| ----------------- | ------------------------------ | --------------- |
| Wait time         | Gate arrival → Work start      | < 10 min        |
| Work duration     | Work start → Work end          | Within estimate |
| Total stay        | Arrival → Departure            | < 30 min avg    |
| Berth utilization | Occupied time / Available time | > 80%           |
| On-time rate      | Arrived within window          | > 85%           |
| No-show rate      | Did not arrive                 | < 5%            |

### Features

| Feature                  | Description                |
| ------------------------ | -------------------------- |
| Key metrics dashboard    | Real-time KPI overview     |
| Wait time chart          | Trend visualization        |
| Work duration chart      | Performance analysis       |
| Date range filters       | Custom period selection    |
| CSV export               | Data download              |
| Berth utilization report | Capacity analysis          |
| On-time rate tracking    | Punctuality metrics        |
| Company performance      | Transport company ranking  |
| Cross-location analytics | Multi-warehouse comparison |
| Scheduled reports        | Auto-generated reports     |
| Custom report builder    | Configurable reports       |
| PDF report generation    | Printable reports          |
| **Trend analysis**       | Week-over-week comparison  |
| **Bottleneck detection** | Identify slow berths/times |
| **Forecast**             | Demand prediction          |

---

## Module 5: Integration Hub

### Purpose

Connect with external systems.

### Integration Types

| Type             | Direction     | Protocol  |
| ---------------- | ------------- | --------- |
| WMS Integration  | Bidirectional | REST API  |
| Hardware API     | Outbound      | REST API  |
| Webhook Receiver | Inbound       | HTTP POST |
| File Exchange    | Bidirectional | CSV/XML   |
| Public API       | Outbound      | REST API  |

### Features

| Feature                    | Description               |
| -------------------------- | ------------------------- |
| WMS REST API (outbound)    | Send events to WMS        |
| Webhook receiver (inbound) | Receive WMS events        |
| ANPR integration           | Camera plate detection    |
| Gate control               | Barrier open/close        |
| LED display control        | Message display           |
| Sync error handling        | Retry logic, alerts       |
| Sync logs                  | Integration audit trail   |
| File exchange (CSV/XML)    | Batch data import/export  |
| Public API                 | Third-party access        |
| API documentation          | OpenAPI/Swagger           |
| SSO (SAML/OAuth)           | Enterprise single sign-on |
| API rate limiting          | Abuse prevention          |
| Webhook replay             | Failed delivery retry     |

### WMS Events

**Outbound (Berth Management → WMS)**:

```
- truck_arrived
- work_started
- work_completed
- shipment_departed
```

**Inbound (WMS → Berth Management)**:

```
- cargo_ready (staging complete)
- inventory_updated
- order_cancelled
```

---

## Module 6: Security & Authentication

### Purpose

Secure access and data protection.

### Features

| Feature                 | Description               |
| ----------------------- | ------------------------- |
| Email/password login    | Standard authentication   |
| JWT token auth          | Stateless API auth        |
| Role-based permissions  | 7 role types              |
| PostgreSQL RLS          | Database-level isolation  |
| Org context per request | Automatic filtering       |
| Password reset          | Self-service recovery     |
| Session management      | Active session control    |
| Account lockout         | Brute-force protection    |
| Audit logging           | Action trail              |
| 2FA (SMS/TOTP)          | Two-factor authentication |
| SSO integration         | SAML/OAuth support        |

### Role Permissions Matrix

| Permission       | Super Admin | Org Admin | WH Manager | Staff    | Transport Admin | Driver | Shipper |
| ---------------- | ----------- | --------- | ---------- | -------- | --------------- | ------ | ------- |
| All orgs         | Yes         | No        | No         | No       | No              | No     | No      |
| Own org          | Yes         | Yes       | View       | View     | No              | No     | No      |
| All warehouses   | Yes         | Yes       | Assigned   | Assigned | Partner         | N/A    | N/A     |
| All reservations | Yes         | Yes       | Assigned   | Assigned | Own             | Own    | Own     |
| Analytics        | Yes         | Yes       | Assigned   | View     | Own             | Own    | Own     |
| User management  | Yes         | Yes       | No         | No       | Own company     | No     | No      |

---

## Module 7: Notification Engine

### Purpose

Communication with all stakeholders.

### Channels

| Channel    | Use Case                   | Provider     |
| ---------- | -------------------------- | ------------ |
| Email      | Confirmations, reports     | SendGrid     |
| SMS        | Real-time alerts, QR codes | Twilio       |
| In-app     | Dashboard notifications    | WebSocket    |
| Push (PWA) | Mobile alerts              | Web Push API |

### Features

| Feature                    | Description            |
| -------------------------- | ---------------------- |
| Email notifications        | Formatted emails       |
| SMS notifications          | Short message alerts   |
| Email templates            | Customizable layouts   |
| SMS templates              | Message templates      |
| Async queue (BullMQ)       | Background processing  |
| Notification preferences   | User opt-in/out        |
| In-app notifications       | Real-time badges       |
| Delivery tracking          | Send status monitoring |
| Push notifications (PWA)   | Mobile push            |
| Unsubscribe management     | Preference center      |
| **Multi-language support** | Japanese, English      |

### Notification Types

| Trigger                  | SMS | Email | In-App |
| ------------------------ | --- | ----- | ------ |
| Reservation created      | Yes | Yes   | Yes    |
| Reservation confirmed    | Yes | Yes   | Yes    |
| 24h reminder             | No  | Yes   | No     |
| 2h reminder              | Yes | No    | No     |
| Truck arrived            | No  | No    | Yes    |
| Work completed           | Yes | No    | Yes    |
| Late arrival warning     | Yes | Yes   | Yes    |
| No-show auto-cancel      | Yes | Yes   | No     |
| Approval needed          | No  | Yes   | Yes    |
| Change approved/rejected | Yes | Yes   | Yes    |

---

## Module 8: Configuration & Settings

### Purpose

Customize system behavior per warehouse.

### Settings Categories

**Reservation Settings**:
| Setting | Description | Default |
|---------|-------------|---------|
| auto_confirm_reservations | Skip manual approval | false |
| advance_booking_days | Max days ahead | 7 |
| min_booking_hours | Min hours ahead | 2 |
| allow_same_day_booking | Day-of bookings | true |
| lead_time_hours | Required notice | 24 |
| peak_slot_limit | Max slots per peak hour | 5 |
| emergency_slots_count | Reserved emergency slots | 2 |

**Berth Assignment**:
| Setting | Description | Default |
|---------|-------------|---------|
| berth_assignment_mode | driver_select/staff_assign/auto | staff_assign |
| allow_driver_see_berth_layout | Show berth map | false |
| temperature_zones | cold/ambient/frozen | all |

**Time Slots**:
| Setting | Description | Default |
|---------|-------------|---------|
| time_slot_duration_minutes | Slot length | 30 |
| working_hours_start | Day start | 07:00 |
| working_hours_end | Day end | 19:00 |
| work_on_weekends | Weekend operation | false |
| peak_hours | High-demand periods | 08:00-12:00 |

**Check-In Rules**:
| Setting | Description | Default |
|---------|-------------|---------|
| early_arrival_tolerance_minutes | Early buffer | 15 |
| late_arrival_tolerance_minutes | Late buffer | 30 |
| auto_cancel_if_no_show | Auto-cancel | true |
| auto_cancel_after_minutes | Timeout | 60 |

**Hardware**:
| Setting | Description | Default |
|---------|-------------|---------|
| has_anpr_camera | ANPR enabled | false |
| has_gate_control | Gate automation | false |
| has_led_display | LED signs | false |
| has_digital_signage | Queue displays | false |
| has_handheld_terminal | Portable devices | false |

---

## Module Interactions

```
                    ┌─────────────────┐
                    │ 6. Security     │
                    │ (Auth, RBAC)    │
                    └────────┬────────┘
                             │ Protects all
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ 1. Org &      │   │ 2. Reservation│   │ 3. Operations │
│ Multi-Tenant  │──▶│ Management    │──▶│ Management    │
└───────────────┘   └───────────────┘   └───────────────┘
                             │                    │
                             ▼                    ▼
                    ┌───────────────┐   ┌───────────────┐
                    │ 4. Analytics  │◀──│ 7. Notif.     │
                    │ & Reporting   │   │ Engine        │
                    └───────────────┘   └───────────────┘
                             │                    │
                             ▼                    ▼
                    ┌───────────────┐   ┌───────────────┐
                    │ 5. Integration│   │ 8. Config &   │
                    │ Hub           │   │ Settings      │
                    └───────────────┘   └───────────────┘
```

---

[Back: Golden Workflow](02-golden-workflow.md) | [Index](00-index.md) | [Next: User Personas](04-user-personas.md)
