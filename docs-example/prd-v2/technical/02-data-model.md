# Data Model & Database Schema

[Back: Architecture](01-architecture.md) | [Index](00-index.md) | [Next: API Spec](03-api-specification.md)

---

## Entity Relationship Diagram

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│ Organization │──────<│   Warehouse  │──────<│    Berth     │
└──────────────┘       └──────────────┘       └──────────────┘
       │                      │                      │
       │                      │                      │
       ▼                      ▼                      │
┌──────────────┐       ┌──────────────┐              │
│    User      │       │  WH_Settings │              │
└──────────────┘       └──────────────┘              │
       │                                             │
       │               ┌─────────────────────────────┘
       │               │
       ▼               ▼
┌──────────────────────────────────────┐
│            Reservation               │
│  - transport_company_id              │
│  - driver_id                         │
│  - shipper_id                        │
│  - berth_id                          │
└──────────────────────────────────────┘
       │
       ▼
┌──────────────┐
│ BerthEvent   │
└──────────────┘
```

---

## Core Schema (PostgreSQL 16)

### Organizations & Multi-Tenancy

```sql
-- Organizations (Tenants)
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  type VARCHAR(50) NOT NULL, -- 'warehouse_operator', 'transport_company', 'shipper'
  subdomain VARCHAR(100) UNIQUE,
  logo_url TEXT,
  contact_email VARCHAR(255),
  contact_phone VARCHAR(50),
  address TEXT,
  settings JSONB DEFAULT '{}',
  status VARCHAR(50) DEFAULT 'active', -- 'active', 'suspended', 'deleted'
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_org_subdomain ON organizations(subdomain);
CREATE INDEX idx_org_type ON organizations(type);
```

### Warehouses

```sql
-- Warehouses (belong to organization)
CREATE TABLE warehouses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  code VARCHAR(50), -- Short code like "TKY-DC1"
  address TEXT,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  timezone VARCHAR(50) DEFAULT 'Asia/Tokyo',
  status VARCHAR(50) DEFAULT 'active', -- 'active', 'maintenance', 'closed'
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_wh_org ON warehouses(org_id);
```

### Berths

```sql
-- Berths (Loading Docks)
CREATE TABLE berths (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  warehouse_id UUID NOT NULL REFERENCES warehouses(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL, -- 'Berth 1', 'Berth 2'
  code VARCHAR(20), -- 'B1', 'B2'
  capacity_tons DECIMAL(10, 2),
  vehicle_types VARCHAR[] DEFAULT '{}', -- ['2t', '4t', '10t', 'container']
  temperature_zone VARCHAR(50) DEFAULT 'ambient', -- 'ambient', 'chilled', 'frozen'
  special_equipment VARCHAR[] DEFAULT '{}', -- ['forklift', 'crane', 'conveyor']
  status VARCHAR(50) DEFAULT 'available', -- 'available', 'occupied', 'maintenance'
  sort_order INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_berth_warehouse ON berths(warehouse_id);
CREATE INDEX idx_berth_temp_zone ON berths(temperature_zone);
```

### Warehouse Settings

```sql
-- Warehouse Settings (per warehouse configuration)
CREATE TABLE warehouse_settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  warehouse_id UUID UNIQUE NOT NULL REFERENCES warehouses(id) ON DELETE CASCADE,

  -- Reservation Settings
  auto_confirm_reservations BOOLEAN DEFAULT false,
  advance_booking_days INT DEFAULT 7,
  min_booking_hours INT DEFAULT 2,
  allow_same_day_booking BOOLEAN DEFAULT true,
  lead_time_hours INT DEFAULT 24, -- Required advance notice
  require_approval_for_changes BOOLEAN DEFAULT true,
  require_approval_for_cancellation_hours INT DEFAULT 2, -- < 2h requires approval

  -- Peak Time Control
  peak_hours_start TIME DEFAULT '08:00',
  peak_hours_end TIME DEFAULT '12:00',
  peak_slot_limit INT DEFAULT 5, -- Max slots per hour during peak

  -- Emergency Slots
  emergency_slots_enabled BOOLEAN DEFAULT true,
  emergency_slots_count INT DEFAULT 2,

  -- Berth Assignment
  berth_assignment_mode VARCHAR(50) DEFAULT 'staff_assign', -- 'driver_select', 'staff_assign', 'auto_assign'
  allow_driver_see_berth_layout BOOLEAN DEFAULT false,

  -- Time Slots
  time_slot_duration_minutes INT DEFAULT 30,
  working_hours_start TIME DEFAULT '07:00',
  working_hours_end TIME DEFAULT '19:00',
  work_on_weekends BOOLEAN DEFAULT false,

  -- Check-In Rules
  early_arrival_tolerance_minutes INT DEFAULT 15,
  late_arrival_tolerance_minutes INT DEFAULT 30,
  auto_cancel_if_no_show BOOLEAN DEFAULT true,
  auto_cancel_after_minutes INT DEFAULT 60,

  -- Notifications
  send_sms_confirmation BOOLEAN DEFAULT true,
  send_sms_reminder BOOLEAN DEFAULT true,
  reminder_hours_before INT DEFAULT 2,

  -- Hardware
  has_anpr_camera BOOLEAN DEFAULT false,
  has_gate_control BOOLEAN DEFAULT false,
  has_led_display BOOLEAN DEFAULT false,
  has_digital_signage BOOLEAN DEFAULT false,
  has_handheld_terminal BOOLEAN DEFAULT false,

  updated_at TIMESTAMP DEFAULT NOW()
);
```

---

### Users & Authentication

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  phone VARCHAR(50),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  role VARCHAR(50) NOT NULL, -- 'super_admin', 'org_admin', 'warehouse_manager', 'staff', 'transport_admin', 'driver', 'shipper'
  org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  warehouse_ids UUID[] DEFAULT '{}', -- Warehouses user can access
  language VARCHAR(10) DEFAULT 'ja', -- 'ja', 'en'
  notification_preferences JSONB DEFAULT '{}',
  status VARCHAR(50) DEFAULT 'active', -- 'active', 'inactive', 'pending'
  last_login_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

### Transport Companies & Drivers

```sql
-- Transport Companies
CREATE TABLE transport_companies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id), -- For self-registration
  name VARCHAR(255) NOT NULL,
  code VARCHAR(50), -- Short code
  contact_person VARCHAR(255),
  contact_email VARCHAR(255),
  contact_phone VARCHAR(50),
  address TEXT,
  on_time_rate DECIMAL(5, 2), -- Calculated performance
  no_show_rate DECIMAL(5, 2),
  total_deliveries INT DEFAULT 0,
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Drivers
CREATE TABLE drivers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id), -- For driver login
  company_id UUID REFERENCES transport_companies(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  phone VARCHAR(50) NOT NULL,
  license_number VARCHAR(100),
  license_plate VARCHAR(50), -- Default vehicle
  vehicle_type VARCHAR(50),
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_driver_company ON drivers(company_id);
CREATE INDEX idx_driver_phone ON drivers(phone);
```

---

### Reservations (Core Table)

```sql
-- Reservations
CREATE TABLE reservations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reservation_number VARCHAR(50) UNIQUE NOT NULL, -- RES-20251125-0001

  -- Multi-tenant
  org_id UUID NOT NULL REFERENCES organizations(id),
  warehouse_id UUID NOT NULL REFERENCES warehouses(id),
  berth_id UUID REFERENCES berths(id),

  -- Parties
  transport_company_id UUID REFERENCES transport_companies(id),
  driver_id UUID REFERENCES drivers(id),
  shipper_id UUID REFERENCES organizations(id),

  -- Scheduling
  reservation_type VARCHAR(50) NOT NULL, -- 'inbound', 'outbound'
  scheduled_date DATE NOT NULL,
  scheduled_start_time TIME NOT NULL,
  scheduled_end_time TIME NOT NULL,
  priority VARCHAR(20) DEFAULT 'normal', -- 'high', 'normal', 'low'
  is_emergency BOOLEAN DEFAULT false,

  -- Cargo Details
  cargo_type VARCHAR(255),
  cargo_quantity INT,
  cargo_unit VARCHAR(50), -- 'pallets', 'boxes', 'tons', 'cases'
  cargo_weight_kg DECIMAL(10, 2),
  temperature_zone VARCHAR(50) DEFAULT 'ambient', -- 'ambient', 'chilled', 'frozen'
  handling_notes TEXT, -- Special handling instructions
  cargo_details JSONB,
  delivery_slip_url TEXT,

  -- Status
  status VARCHAR(50) NOT NULL DEFAULT 'pending',
  -- 'pending', 'confirmed', 'arrived_at_gate', 'at_berth',
  -- 'work_in_progress', 'inspection', 'work_completed', 'departed',
  -- 'cancelled', 'no_show', 'rejected'

  -- Timestamps
  gate_arrival_time TIMESTAMP,
  berth_arrival_time TIMESTAMP,
  work_start_time TIMESTAMP,
  inspection_time TIMESTAMP,
  work_end_time TIMESTAMP,
  departure_time TIMESTAMP,

  -- Vehicle
  vehicle_type VARCHAR(50),
  vehicle_plate VARCHAR(50),
  driver_name VARCHAR(255),
  driver_phone VARCHAR(50),

  -- WMS Integration
  wms_order_id VARCHAR(255),
  wms_sync_status VARCHAR(50), -- 'pending', 'synced', 'failed'
  wms_synced_at TIMESTAMP,

  -- Confirmation
  confirmed_at TIMESTAMP,
  confirmed_by UUID REFERENCES users(id),

  -- BOL (Outbound)
  bol_number VARCHAR(100),
  bol_signed_at TIMESTAMP,
  bol_signature_url TEXT,
  bol_pdf_url TEXT,

  -- Cancellation
  cancelled_at TIMESTAMP,
  cancelled_by UUID REFERENCES users(id),
  cancellation_reason TEXT,

  -- Notes
  notes TEXT,
  internal_notes TEXT,

  -- Audit
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
) PARTITION BY RANGE (scheduled_date);

-- Indexes
CREATE INDEX idx_res_warehouse_date ON reservations(warehouse_id, scheduled_date);
CREATE INDEX idx_res_status ON reservations(status);
CREATE INDEX idx_res_org ON reservations(org_id);
CREATE INDEX idx_res_number ON reservations(reservation_number);
CREATE INDEX idx_res_plate ON reservations(vehicle_plate);
CREATE INDEX idx_res_temp_zone ON reservations(temperature_zone);

-- Partitions (create for each month)
CREATE TABLE reservations_2025_11 PARTITION OF reservations
  FOR VALUES FROM ('2025-11-01') TO ('2025-12-01');
CREATE TABLE reservations_2025_12 PARTITION OF reservations
  FOR VALUES FROM ('2025-12-01') TO ('2026-01-01');
-- Continue for future months...
```

---

### Approval Requests

```sql
-- Approval Requests (for changes and cancellations)
CREATE TABLE approval_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reservation_id UUID NOT NULL REFERENCES reservations(id) ON DELETE CASCADE,
  request_type VARCHAR(50) NOT NULL, -- 'time_change', 'date_change', 'cancellation', 'berth_change'

  -- Original values
  original_data JSONB NOT NULL,

  -- Requested changes
  requested_data JSONB NOT NULL,

  -- Request details
  reason TEXT,
  requested_by UUID REFERENCES users(id),
  requested_at TIMESTAMP DEFAULT NOW(),

  -- Resolution
  status VARCHAR(50) DEFAULT 'pending', -- 'pending', 'approved', 'rejected'
  resolved_by UUID REFERENCES users(id),
  resolved_at TIMESTAMP,
  resolution_notes TEXT
);

CREATE INDEX idx_approval_res ON approval_requests(reservation_id);
CREATE INDEX idx_approval_status ON approval_requests(status);
```

---

### Berth Events (Audit Trail)

```sql
-- Berth Events
CREATE TABLE berth_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reservation_id UUID NOT NULL REFERENCES reservations(id) ON DELETE CASCADE,
  event_type VARCHAR(50) NOT NULL,
  -- 'gate_arrival', 'berth_arrival', 'work_start', 'inspection',
  -- 'work_end', 'departure', 'anpr_scan', 'manual_override',
  -- 'status_change', 'berth_reassign'

  timestamp TIMESTAMP NOT NULL DEFAULT NOW(),

  metadata JSONB, -- Flexible: { plate_number, camera_id, image_url, staff_id, old_status, new_status }

  created_by UUID REFERENCES users(id),
  device_type VARCHAR(50), -- 'mobile', 'tablet', 'anpr', 'handheld'
  device_id VARCHAR(100)
);

CREATE INDEX idx_event_res ON berth_events(reservation_id);
CREATE INDEX idx_event_timestamp ON berth_events(timestamp);
CREATE INDEX idx_event_type ON berth_events(event_type);
```

---

### Analytics (Materialized Views)

```sql
-- Daily Berth Metrics
CREATE MATERIALIZED VIEW daily_berth_metrics AS
SELECT
  warehouse_id,
  DATE(scheduled_date) AS date,
  berth_id,
  temperature_zone,
  COUNT(*) AS total_reservations,
  COUNT(*) FILTER (WHERE status = 'departed') AS completed_count,
  COUNT(*) FILTER (WHERE status = 'no_show') AS no_show_count,
  COUNT(*) FILTER (WHERE status = 'cancelled') AS cancelled_count,
  AVG(EXTRACT(EPOCH FROM (work_start_time - gate_arrival_time))/60)
    FILTER (WHERE work_start_time IS NOT NULL) AS avg_wait_minutes,
  AVG(EXTRACT(EPOCH FROM (work_end_time - work_start_time))/60)
    FILTER (WHERE work_end_time IS NOT NULL) AS avg_work_minutes,
  AVG(EXTRACT(EPOCH FROM (departure_time - gate_arrival_time))/60)
    FILTER (WHERE departure_time IS NOT NULL) AS avg_total_minutes,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY
    EXTRACT(EPOCH FROM (work_start_time - gate_arrival_time))/60) AS p95_wait_minutes
FROM reservations
WHERE gate_arrival_time IS NOT NULL
GROUP BY warehouse_id, DATE(scheduled_date), berth_id, temperature_zone;

CREATE UNIQUE INDEX ON daily_berth_metrics (warehouse_id, date, berth_id);

-- Refresh every 15 min
-- SELECT cron.schedule('refresh-daily-metrics', '*/15 * * * *',
--   'REFRESH MATERIALIZED VIEW CONCURRENTLY daily_berth_metrics');
```

---

## Row-Level Security (RLS)

```sql
-- Enable RLS on all multi-tenant tables
ALTER TABLE warehouses ENABLE ROW LEVEL SECURITY;
ALTER TABLE berths ENABLE ROW LEVEL SECURITY;
ALTER TABLE reservations ENABLE ROW LEVEL SECURITY;
ALTER TABLE berth_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Policy: Organization isolation
CREATE POLICY org_isolation ON warehouses
  FOR ALL USING (org_id = current_setting('app.current_org_id')::uuid);

CREATE POLICY org_isolation ON reservations
  FOR ALL USING (org_id = current_setting('app.current_org_id')::uuid);

-- Super admin bypass
CREATE POLICY super_admin_access ON warehouses
  FOR ALL USING (current_setting('app.user_role') = 'super_admin');

-- Middleware sets context:
-- SET LOCAL app.current_org_id = '<user_org_id>';
-- SET LOCAL app.user_role = '<user_role>';
```

---

## Data Retention

| Data Type | Retention | Archive Strategy |
|-----------|-----------|------------------|
| Reservations | 2 years | S3 Glacier |
| Berth Events | 1 year | S3 Glacier |
| Audit Logs | 90 days | CloudWatch |
| Analytics | Forever | Materialized views |
| Files (BOL, slips) | 7 years | S3 Standard-IA |

---

[Back: Architecture](01-architecture.md) | [Index](00-index.md) | [Next: API Spec](03-api-specification.md)
