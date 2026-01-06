# Integrations

[Back: API Spec](03-api-specification.md) | [Index](00-index.md) | [Next: Security](05-security.md)

---

## Integration Overview

| System           | Direction     | Protocol             | Priority |
| ---------------- | ------------- | -------------------- | -------- |
| WMS              | Bidirectional | REST API + Webhooks  | High     |
| ANPR Camera      | Inbound       | REST Webhook         | High     |
| Gate Control     | Outbound      | REST API             | Medium   |
| LED Display      | Outbound      | REST API             | Medium   |
| Digital Signage  | Outbound      | REST API             | Medium   |
| SMS (Twilio)     | Outbound      | REST API             | High     |
| Email (SendGrid) | Outbound      | REST API             | High     |
| SSO (SAML/OAuth) | Bidirectional | SAML 2.0 / OAuth 2.0 | Medium   |

---

## WMS Integration

### Architecture

```
┌─────────────┐                    ┌─────────────┐
│   berth-managerment  │◄───── REST ───────►│    WMS      │
│   Backend   │                    │   System    │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       │  POST /webhooks/wms/*            │  POST /wms/notify/*
       │◄─────────────────────────────────│
       │                                  │
       │  GET /api/wms/pick-list          │
       │─────────────────────────────────►│
       │                                  │
```

### Outbound Events (berth-managerment → WMS)

#### Truck Arrived

```http
POST https://wms.customer.com/api/berth-managerment/truck-arrived
Content-Type: application/json
X-berth-managerment-Signature: sha256=...

{
  "event": "truck_arrived",
  "timestamp": "2025-11-25T08:55:00Z",
  "reservation": {
    "id": "uuid",
    "reservation_number": "RES-20251125-0001",
    "type": "inbound",
    "wms_order_id": "WMS-12345"
  },
  "truck": {
    "plate": "Tokyo 300 あ 12-34",
    "driver_name": "Yamada Taro",
    "driver_phone": "+81901234567"
  },
  "cargo": {
    "type": "electronics",
    "quantity": 12,
    "unit": "pallets",
    "weight_kg": 2400,
    "temperature_zone": "ambient"
  },
  "berth": {
    "id": "uuid",
    "name": "Berth 3"
  }
}
```

#### Work Completed (Inbound)

```json
{
  "event": "work_completed",
  "timestamp": "2025-11-25T09:20:00Z",
  "reservation": {
    "id": "uuid",
    "type": "inbound",
    "wms_order_id": "WMS-12345"
  },
  "metrics": {
    "gate_arrival": "2025-11-25T08:55:00Z",
    "work_start": "2025-11-25T08:58:00Z",
    "work_end": "2025-11-25T09:20:00Z",
    "wait_minutes": 3,
    "work_minutes": 22
  }
}
```

#### Shipment Departed (Outbound)

```json
{
  "event": "shipment_departed",
  "timestamp": "2025-11-25T09:30:00Z",
  "reservation": {
    "id": "uuid",
    "type": "outbound",
    "wms_order_id": "WMS-OUT-9876"
  },
  "shipment": {
    "bol_number": "BOL-20251125-0042",
    "bol_pdf_url": "https://berth-managerment.com/bol/BOL-...",
    "items": [
      { "sku": "BOX-A", "quantity": 30, "weight_kg": 450 },
      { "sku": "BOX-B", "quantity": 20, "weight_kg": 200 }
    ],
    "total_weight_kg": 1250
  },
  "truck": {
    "plate": "Tokyo 300 あ 12-34"
  }
}
```

### Inbound Events (WMS → berth-managerment)

#### Cargo Ready (for outbound pickup)

```http
POST https://api.berth-managerment.com/v1/webhooks/wms/cargo-ready
Content-Type: application/json
X-WMS-Signature: sha256=...

{
  "event": "cargo_ready",
  "wms_order_id": "WMS-OUT-9876",
  "staging_location": "STAGE-05",
  "items": [
    {
      "sku": "BOX-A",
      "description": "Electronics Components",
      "quantity": 30,
      "weight_kg": 450,
      "warehouse_location": "A-12-03"
    },
    {
      "sku": "BOX-B",
      "description": "Cables & Accessories",
      "quantity": 20,
      "weight_kg": 200,
      "warehouse_location": "A-14-01"
    }
  ],
  "total_weight_kg": 1250,
  "special_instructions": "Handle with care - fragile"
}
```

### Pick List API

```http
GET https://wms.customer.com/api/orders/WMS-OUT-9876/pick-list
Authorization: Bearer <wms_token>
```

Response:

```json
{
  "order_id": "WMS-OUT-9876",
  "staging_location": "STAGE-05",
  "items": [
    {
      "sku": "BOX-A",
      "description": "Electronics Components",
      "quantity": 30,
      "weight_kg": 15,
      "location": "A-12-03",
      "batch_number": "B20251120-001"
    }
  ],
  "total_items": 50,
  "total_weight_kg": 1250,
  "status": "ready_for_pickup"
}
```

---

## Hardware Integration

### ANPR Camera Integration

#### Plate Detection Webhook

```http
POST https://api.berth-managerment.com/v1/hardware/camera/:camera_id/plate-detected
Content-Type: application/json
X-Camera-API-Key: <api_key>

{
  "camera_id": "CAM-GATE-1",
  "location": "entrance_gate",
  "timestamp": "2025-11-25T08:55:00Z",
  "plate": {
    "number": "Tokyo 300 あ 12-34",
    "confidence": 0.98,
    "region": "JP"
  },
  "image": {
    "url": "https://s3.../anpr/20251125/085500-CAM-GATE-1.jpg",
    "thumbnail_url": "https://s3.../anpr/20251125/085500-CAM-GATE-1-thumb.jpg"
  },
  "vehicle": {
    "type": "truck",
    "color": "white",
    "direction": "entering"
  }
}
```

#### berth-managerment Response

```json
{
  "action": "allow",
  "reservation_id": "uuid",
  "berth_assignment": {
    "berth_id": "uuid",
    "name": "Berth 3"
  },
  "display_message": "Tokyo 300 あ → Berth 3",
  "gate_action": "open"
}
```

### Gate Control API

#### Open Gate

```http
POST https://gate-controller.warehouse.local/api/gates/GATE-1/open
Authorization: Bearer <gate_token>

{
  "reason": "reservation_check_in",
  "reservation_id": "uuid",
  "plate": "Tokyo 300 あ 12-34",
  "duration_seconds": 30
}
```

#### Close Gate

```http
POST https://gate-controller.warehouse.local/api/gates/GATE-1/close
```

### LED Display API

#### Update Display

```http
POST https://led-controller.warehouse.local/api/displays/LED-ENTRANCE/message
Authorization: Bearer <led_token>

{
  "message": "Tokyo 300 あ → Berth 3",
  "style": {
    "color": "green",
    "size": "large",
    "animation": "scroll"
  },
  "duration_seconds": 60,
  "priority": 1
}
```

### Digital Signage API

#### Update Queue Display

```http
POST https://signage.warehouse.local/api/screens/QUEUE-SCREEN-1/update
Authorization: Bearer <signage_token>

{
  "layout": "queue_status",
  "data": {
    "title": "Current Queue Status",
    "berths": [
      {
        "name": "Berth 1",
        "status": "occupied",
        "truck": "ABC-111",
        "remaining_minutes": 15
      },
      {
        "name": "Berth 2",
        "status": "available"
      },
      {
        "name": "Berth 3",
        "status": "occupied",
        "truck": "Tokyo 300 あ",
        "remaining_minutes": 22
      }
    ],
    "waiting": [
      { "position": 1, "truck": "XYZ-999", "wait_time": "5 min" }
    ]
  }
}
```

---

## SMS Integration (Twilio)

### Configuration

```typescript
// Environment variables
TWILIO_ACCOUNT_SID = ACxxxxx;
TWILIO_AUTH_TOKEN = xxxxx;
TWILIO_PHONE_NUMBER = +81501234567;
```

### Send SMS

```typescript
import twilio from 'twilio';

const client = twilio(process.env.TWILIO_ACCOUNT_SID, process.env.TWILIO_AUTH_TOKEN);

async function sendSMS(to: string, body: string): Promise<void> {
  await client.messages.create({
    to,
    from: process.env.TWILIO_PHONE_NUMBER,
    body,
  });
}
```

### SMS Templates

| Template         | Trigger               | Content              |
| ---------------- | --------------------- | -------------------- |
| Confirmation     | Reservation confirmed | Berth, time, QR link |
| Reminder (2h)    | 2 hours before        | Time, berth, QR link |
| Check-in success | Gate arrival          | Berth directions     |
| Work complete    | Departure             | Duration summary     |
| Change approved  | Approval granted      | New time/date        |
| Late warning     | 15 min late           | Contact info         |

---

## Email Integration (SendGrid)

### Configuration

```typescript
SENDGRID_API_KEY=SG.xxxxx
SENDGRID_FROM_EMAIL=noreply@berth-managerment.com
SENDGRID_FROM_NAME=berth-managerment
```

### Send Email

```typescript
import sgMail from '@sendgrid/mail';

sgMail.setApiKey(process.env.SENDGRID_API_KEY);

async function sendEmail(
  to: string,
  subject: string,
  templateId: string,
  data: Record<string, any>,
): Promise<void> {
  await sgMail.send({
    to,
    from: {
      email: process.env.SENDGRID_FROM_EMAIL,
      name: process.env.SENDGRID_FROM_NAME,
    },
    subject,
    templateId,
    dynamicTemplateData: data,
  });
}
```

### Email Templates

| Template ID       | Trigger               | Content            |
| ----------------- | --------------------- | ------------------ |
| `d-confirm`       | Reservation confirmed | Full details, QR   |
| `d-reminder24h`   | 24h before            | Reminder           |
| `d-complete`      | Departure             | Trip summary       |
| `d-daily-report`  | End of day            | Manager summary    |
| `d-weekly-report` | Monday 8 AM           | Weekly analytics   |
| `d-bol`           | BOL signed            | BOL PDF attachment |

---

## SSO Integration

### SAML 2.0

```typescript
// SAML configuration
{
  entryPoint: 'https://idp.customer.com/sso/saml',
  issuer: 'berth-managerment.com',
  callbackUrl: 'https://api.berth-managerment.com/v1/auth/saml/callback',
  cert: 'IDP_CERTIFICATE',
  signatureAlgorithm: 'sha256',
  digestAlgorithm: 'sha256'
}
```

### OAuth 2.0 (Google, Azure AD)

```typescript
// OAuth configuration
{
  google: {
    clientID: 'xxx.apps.googleusercontent.com',
    clientSecret: 'xxx',
    callbackURL: 'https://api.berth-managerment.com/v1/auth/google/callback',
    scope: ['email', 'profile']
  },
  azureAD: {
    clientID: 'xxx',
    clientSecret: 'xxx',
    tenant: 'xxx',
    callbackURL: 'https://api.berth-managerment.com/v1/auth/azure/callback'
  }
}
```

---

## Webhook Security

### Signature Verification

All outbound webhooks include HMAC signature:

```
X-berth-managerment-Signature: sha256=<signature>
X-berth-managerment-Timestamp: 1700000000
```

Verification:

```typescript
function verifyWebhook(
  payload: string,
  signature: string,
  timestamp: string,
  secret: string,
): boolean {
  const signedPayload = `${timestamp}.${payload}`;
  const expectedSig = crypto.createHmac('sha256', secret).update(signedPayload).digest('hex');

  return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(`sha256=${expectedSig}`));
}
```

### Retry Policy

| Attempt | Delay      |
| ------- | ---------- |
| 1       | Immediate  |
| 2       | 1 minute   |
| 3       | 5 minutes  |
| 4       | 30 minutes |
| 5       | 2 hours    |

After 5 failures: Mark as failed, notify admin

---

## Sync Status Tracking

```sql
-- Integration sync logs
CREATE TABLE integration_sync_logs (
  id UUID PRIMARY KEY,
  integration_type VARCHAR(50), -- 'wms', 'hardware', 'sms', 'email'
  direction VARCHAR(10), -- 'inbound', 'outbound'
  event_type VARCHAR(100),
  payload JSONB,
  status VARCHAR(50), -- 'pending', 'success', 'failed'
  attempts INT DEFAULT 0,
  last_attempt_at TIMESTAMP,
  error_message TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

[Back: API Spec](03-api-specification.md) | [Index](00-index.md) | [Next: Security](05-security.md)
