# API Specification

[Back: Data Model](02-data-model.md) | [Index](00-index.md) | [Next: Integrations](04-integrations.md)

---

## Base URL

```
Production:  https://api.berth-managerment.com/v1
Staging:     https://staging-api.berth-managerment.com/v1
Development: http://localhost:3000/v1
```

---

## Authentication

All endpoints (except `/auth/login` and `/auth/register`) require JWT token:

```
Authorization: Bearer <jwt_token>
```

### JWT Payload

```json
{
  "user_id": "uuid",
  "org_id": "uuid",
  "role": "warehouse_manager",
  "warehouse_ids": ["uuid1", "uuid2"],
  "exp": 1700000000
}
```

---

## Response Format

### Success Response

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request",
    "details": [{ "field": "email", "message": "Invalid email format" }]
  }
}
```

---

## Endpoints Overview

| Category      | Count | Base Path        |
| ------------- | ----- | ---------------- |
| Auth          | 5     | `/auth`          |
| Organizations | 8     | `/organizations` |
| Warehouses    | 10    | `/warehouses`    |
| Reservations  | 15    | `/reservations`  |
| Check-In/Out  | 8     | `/operations`    |
| Analytics     | 8     | `/analytics`     |
| Integrations  | 10    | `/integrations`  |
| Notifications | 5     | `/notifications` |
| Hardware      | 6     | `/hardware`      |

**Total: 75+ endpoints**

---

## Auth Endpoints

### Register

```
POST /auth/register
```

```json
{
  "email": "user@example.com",
  "password": "SecurePass123",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+81901234567",
  "role": "org_admin",
  "org_name": "ABC Logistics"
}
```

### Login

```
POST /auth/login
```

```json
{
  "email": "user@example.com",
  "password": "SecurePass123"
}
```

**Response:**

```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ...",
  "expires_in": 3600,
  "user": { "id": "uuid", "role": "org_admin" }
}
```

### Refresh Token

```
POST /auth/refresh-token
```

### Forgot Password

```
POST /auth/forgot-password
```

### Reset Password

```
POST /auth/reset-password
```

---

## Organizations

```
POST   /organizations              Create org (super admin)
GET    /organizations              List orgs (super admin)
GET    /organizations/:id          Get org details
PUT    /organizations/:id          Update org
DELETE /organizations/:id          Delete org

GET    /organizations/:id/users    List org users
POST   /organizations/:id/users    Add user to org
POST   /organizations/:id/invite   Send invitation
```

---

## Warehouses

```
POST   /warehouses                      Create warehouse
GET    /warehouses                      List warehouses (in org)
GET    /warehouses/:id                  Get warehouse details
PUT    /warehouses/:id                  Update warehouse
DELETE /warehouses/:id                  Delete warehouse

GET    /warehouses/:id/berths           List berths
POST   /warehouses/:id/berths           Create berth
PUT    /warehouses/:id/berths/:berthId  Update berth

GET    /warehouses/:id/settings         Get settings
PUT    /warehouses/:id/settings         Update settings
```

---

## Reservations

### Create Reservation

```
POST /reservations
```

```json
{
  "warehouse_id": "uuid",
  "scheduled_date": "2025-11-25",
  "scheduled_start_time": "09:00",
  "scheduled_end_time": "09:30",
  "reservation_type": "inbound",
  "temperature_zone": "ambient",
  "handling_notes": "Fragile, handle with care",
  "priority": "normal",
  "cargo_type": "electronics",
  "cargo_quantity": 12,
  "cargo_unit": "pallets",
  "cargo_weight_kg": 2400,
  "vehicle_type": "4t",
  "vehicle_plate": "Tokyo 300 あ 12-34",
  "driver_name": "Yamada Taro",
  "driver_phone": "+81-90-1234-5678",
  "transport_company_id": "uuid",
  "shipper_id": "uuid",
  "delivery_slip_url": "https://s3.../slip.pdf"
}
```

**Response (201 Created):**

```json
{
  "id": "uuid",
  "reservation_number": "RES-20251125-0001",
  "status": "pending",
  "qr_code_url": "https://navi.port/c/RES-20251125-0001",
  "estimated_wait_minutes": 5,
  "lead_time_valid": true,
  "peak_slot_available": true,
  "created_at": "2025-11-24T10:30:00Z"
}
```

### List Reservations

```
GET /reservations
```

Query params:

- `warehouse_id` (required)
- `date_from`, `date_to`
- `status` (comma-separated)
- `temperature_zone`
- `priority`
- `page`, `limit`

### Get Reservation

```
GET /reservations/:id
```

### Update Reservation

```
PUT /reservations/:id
```

### Delete Reservation

```
DELETE /reservations/:id
```

### Confirm Reservation

```
POST /reservations/:id/confirm
```

```json
{
  "berth_id": "uuid",
  "internal_notes": "Priority shipment"
}
```

### Cancel Reservation

```
POST /reservations/:id/cancel
```

```json
{
  "reason": "Vehicle breakdown"
}
```

### Request Change (triggers approval)

```
POST /reservations/:id/request-change
```

```json
{
  "new_scheduled_date": "2025-11-25",
  "new_scheduled_start_time": "14:00",
  "reason": "Driver scheduling conflict"
}
```

### Bulk Confirm

```
POST /reservations/bulk-confirm
```

```json
{
  "reservation_ids": ["uuid1", "uuid2", "uuid3"]
}
```

### Emergency Booking

```
POST /reservations/emergency
```

(Same as create, but bypasses lead time rules)

---

## Operations (Check-In/Out)

### Check-In (Gate Arrival)

```
POST /operations/check-in
```

```json
{
  "reservation_id": "uuid",
  "method": "qr_scan",
  "timestamp": "2025-11-25T08:55:00Z",
  "gate_id": "GATE-1"
}
```

### ANPR Check-In (from camera)

```
POST /operations/anpr-check-in
```

```json
{
  "plate_number": "Tokyo 300 あ 12-34",
  "camera_id": "CAM-GATE-1",
  "image_url": "https://s3.../anpr/img.jpg",
  "timestamp": "2025-11-25T08:55:00Z"
}
```

### Berth Arrival

```
POST /operations/berth-arrival
```

```json
{
  "reservation_id": "uuid",
  "berth_id": "uuid"
}
```

### Work Start

```
POST /operations/work-start
```

```json
{
  "reservation_id": "uuid"
}
```

### Inspection Complete (outbound)

```
POST /operations/inspection-complete
```

```json
{
  "reservation_id": "uuid",
  "inspection_passed": true,
  "notes": "All items verified"
}
```

### Work Complete

```
POST /operations/work-complete
```

```json
{
  "reservation_id": "uuid"
}
```

### Sign BOL (outbound)

```
POST /operations/sign-bol
```

```json
{
  "reservation_id": "uuid",
  "signature_image": "data:image/png;base64,...",
  "driver_confirmed_items": true
}
```

### Check-Out (Departure)

```
POST /operations/check-out
```

```json
{
  "reservation_id": "uuid"
}
```

### Manual Override

```
POST /operations/manual-override
```

```json
{
  "reservation_id": "uuid",
  "action": "check_in",
  "reason": "QR scan failed"
}
```

---

## Schedule

### Get Daily Schedule

```
GET /warehouses/:id/schedule
```

Query: `date=2025-11-25`

**Response:**

```json
{
  "date": "2025-11-25",
  "berths": [
    {
      "berth_id": "uuid",
      "name": "Berth 1",
      "temperature_zone": "chilled",
      "slots": [
        {
          "time_start": "09:00",
          "time_end": "09:30",
          "reservation": {
            "id": "uuid",
            "reservation_number": "RES-...",
            "status": "confirmed",
            "truck_plate": "Tokyo 300 あ",
            "company": "XYZ Logistics",
            "cargo": "12 pallets",
            "temperature_zone": "chilled",
            "priority": "normal"
          }
        }
      ]
    }
  ],
  "pending_count": 3,
  "waiting_area": [{ "reservation_id": "uuid", "waiting_since": "08:45" }]
}
```

---

## Approval Requests

### List Pending Approvals

```
GET /approval-requests?status=pending
```

### Approve Request

```
POST /approval-requests/:id/approve
```

```json
{
  "notes": "Approved, berth available"
}
```

### Reject Request

```
POST /approval-requests/:id/reject
```

```json
{
  "reason": "No slots available at requested time"
}
```

---

## Analytics

```
GET /analytics/summary
    ?warehouse_id=uuid
    &date_from=2025-11-01
    &date_to=2025-11-30

GET /analytics/wait-times
GET /analytics/work-durations
GET /analytics/berth-utilization
GET /analytics/on-time-rate
GET /analytics/throughput
GET /analytics/company-performance
GET /analytics/cross-location        (org admin only)
GET /analytics/trend                 (week-over-week)
```

**Summary Response:**

```json
{
  "date_range": { "from": "2025-11-01", "to": "2025-11-30" },
  "totals": {
    "reservations": 450,
    "completed": 420,
    "cancelled": 20,
    "no_show": 10
  },
  "averages": {
    "wait_time_minutes": 8.5,
    "work_duration_minutes": 24.3,
    "total_stay_minutes": 32.8
  },
  "rates": {
    "on_time_rate": 0.87,
    "no_show_rate": 0.022,
    "berth_utilization": 0.78
  },
  "by_temperature_zone": {
    "ambient": { "count": 350, "avg_wait": 7.2 },
    "chilled": { "count": 80, "avg_wait": 10.1 },
    "frozen": { "count": 20, "avg_wait": 12.5 }
  }
}
```

---

## WMS Integration

### Outbound: berth-managerment → WMS

```
POST /integrations/wms/notify-arrival
POST /integrations/wms/notify-work-complete
POST /integrations/wms/notify-departure
```

### Inbound: WMS → berth-managerment

```
POST /webhooks/wms/cargo-ready
POST /webhooks/wms/order-update
POST /webhooks/wms/order-cancel
```

### Get Pick List (outbound)

```
GET /integrations/wms/pick-list/:reservation_id
```

---

## Hardware

```
POST /hardware/gate/:id/open
POST /hardware/gate/:id/close
POST /hardware/camera/:id/plate-detected     (ANPR webhook)
POST /hardware/led/:id/display
POST /hardware/signage/:id/update
GET  /hardware/status                        (all devices)
```

---

## WebSocket Events

### Connection

```javascript
const socket = io('wss://api.berth-managerment.com', {
  auth: { token: 'Bearer <jwt>' },
});

// Join warehouse room
socket.emit('join', { warehouse_id: 'uuid' });
```

### Events (Server → Client)

```javascript
// Reservation status changed
socket.on('reservation:status', (data) => {
  // { reservation_id, old_status, new_status, timestamp }
});

// Truck arrived
socket.on('truck:arrived', (data) => {
  // { reservation_id, berth_id, plate, driver }
});

// Berth status changed
socket.on('berth:status', (data) => {
  // { berth_id, status, reservation_id }
});

// Approval request created
socket.on('approval:new', (data) => {
  // { approval_id, reservation_id, request_type }
});
```

---

## Rate Limiting

| Endpoint Type       | Limit    |
| ------------------- | -------- |
| Authentication      | 10/min   |
| Read operations     | 100/min  |
| Write operations    | 50/min   |
| Bulk operations     | 10/min   |
| Webhooks (incoming) | 1000/min |

---

## Error Codes

| Code                  | HTTP | Description                   |
| --------------------- | ---- | ----------------------------- |
| `VALIDATION_ERROR`    | 400  | Invalid request data          |
| `UNAUTHORIZED`        | 401  | Authentication required       |
| `FORBIDDEN`           | 403  | Insufficient permissions      |
| `NOT_FOUND`           | 404  | Resource not found            |
| `CONFLICT`            | 409  | Resource conflict (duplicate) |
| `RATE_LIMITED`        | 429  | Too many requests             |
| `LEAD_TIME_VIOLATION` | 400  | Booking too close to slot     |
| `PEAK_LIMIT_EXCEEDED` | 400  | Peak time slots full          |
| `APPROVAL_REQUIRED`   | 400  | Change requires approval      |
| `BERTH_UNAVAILABLE`   | 400  | Berth not available           |
| `TEMP_ZONE_MISMATCH`  | 400  | Cargo/berth temp mismatch     |

---

[Back: Data Model](02-data-model.md) | [Index](00-index.md) | [Next: Integrations](04-integrations.md)
