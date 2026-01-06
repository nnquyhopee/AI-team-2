# berth-managerment API Documentation

OpenAPI 3.0 specification for berth-managerment Warehouse Berth Management System API.

## Files

- **`openapi.yaml`**: Complete OpenAPI 3.0 specification

## API Overview

### Base URLs

- **Production**: `https://api.berth-managerment.com/v1`
- **Staging**: `https://staging-api.berth-managerment.com/v1`
- **Development**: `http://localhost:3000/v1`

### Authentication

All endpoints (except `/auth/*`) require JWT Bearer token:

```
Authorization: Bearer <your_jwt_token>
```

### Rate Limiting

- 100 requests/minute per IP
- 1000 requests/hour per authenticated user

## API Sections

### 1. Auth (`/auth/*`)

- Register new users
- Login with email/password
- Refresh access tokens
- Password reset

### 2. Organizations (`/organizations/*`)

- Create and manage organizations
- Organization user management
- Invite users to organization
- **Upload organization logo** (S3/MinIO with presigned URLs)

### 3. Warehouses (`/warehouses/*`)

- Create and manage warehouses
- Berth management
- Warehouse settings configuration

### 4. Reservations (`/reservations/*`)

- Create, read, update, delete reservations
- Confirm/cancel reservations
- Assign berths to reservations
- Filter by status, date, warehouse

### 5. Check-In/Out (`/check-in`, `/check-out`)

- Gate check-in for trucks
- QR code landing page
- Work start/end tracking
- Check-out processing

### 6. Schedule (`/warehouses/{id}/schedule/*`)

- Get daily schedule by warehouse
- Bulk confirm reservations
- Time slot management

### 7. Analytics (`/analytics/*`)

- Berth utilization metrics
- Wait time analysis
- Work duration statistics
- Throughput trends
- Cross-location analytics

### 8. Integrations

- WMS webhooks (cargo ready notifications)
- WMS notifications (arrival, completion)
- Hardware integration stubs (gates, ANPR cameras, LED displays)

## Quick Start

### 1. View the Spec

**Option A: Swagger UI (Recommended)**

```bash
# Install Swagger UI
npm install -g swagger-ui-express

# Serve the API docs
npx swagger-ui-serve docs/api/openapi.yaml
```

Then open: `http://localhost:8080`

**Option B: Swagger Editor Online**

1. Go to https://editor.swagger.io/
2. Copy and paste the contents of `openapi.yaml`

**Option C: VS Code Extension**

1. Install "Swagger Viewer" extension
2. Open `openapi.yaml`
3. Right-click → "Preview Swagger"

### 2. Test the API

**Using curl:**

```bash
# Login
curl -X POST https://api.berth-managerment.com/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "yourpassword"
  }'

# Create reservation (with token)
curl -X POST https://api.berth-managerment.com/v1/reservations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your_token>" \
  -d '{
    "warehouse_id": "uuid",
    "scheduled_date": "2025-11-25",
    "scheduled_start_time": "09:00",
    "scheduled_end_time": "09:30",
    "reservation_type": "inbound",
    "vehicle_plate": "Tokyo 300 あ 12-34",
    "driver_phone": "+81-90-1234-5678"
  }'
```

**Using Postman:**

1. Import `openapi.yaml` into Postman
2. Set environment variable for `base_url`
3. Add Bearer token to Collection authorization
4. Start making requests!

### 3. Generate Client SDKs

Use [OpenAPI Generator](https://openapi-generator.tech/) to generate client libraries:

```bash
# Install OpenAPI Generator
npm install @openapitools/openapi-generator-cli -g

# Generate TypeScript client
openapi-generator-cli generate \
  -i docs/api/openapi.yaml \
  -g typescript-axios \
  -o ./sdk/typescript

# Generate Python client
openapi-generator-cli generate \
  -i docs/api/openapi.yaml \
  -g python \
  -o ./sdk/python

# Generate Java client
openapi-generator-cli generate \
  -i docs/api/openapi.yaml \
  -g java \
  -o ./sdk/java
```

## Key Endpoints

### Create Reservation

```http
POST /reservations
Content-Type: application/json
Authorization: Bearer <token>

{
  "warehouse_id": "uuid",
  "scheduled_date": "2025-11-25",
  "scheduled_start_time": "09:00",
  "scheduled_end_time": "09:30",
  "reservation_type": "inbound",
  "cargo_type": "electronics",
  "cargo_quantity": 12,
  "cargo_unit": "pallets",
  "vehicle_type": "4t",
  "vehicle_plate": "Tokyo 300 あ 12-34",
  "driver_phone": "+81-90-1234-5678",
  "driver_name": "Yamada Taro",
  "transport_company_id": "uuid",
  "delivery_slip_url": "https://s3.../slip.pdf"
}
```

**Response:**

```json
{
  "id": "res-uuid",
  "status": "scheduled",
  "qr_code_url": "https://navi.port/c/res-uuid",
  "confirmation_required": true,
  "estimated_wait_minutes": 5,
  "created_at": "2025-11-24T10:30:00Z"
}
```

### Check-In Truck

```http
POST /check-in
Content-Type: application/json
Authorization: Bearer <token>

{
  "reservation_id": "uuid",
  "timestamp": "2025-11-25T08:55:00Z",
  "method": "qr_scan",
  "vehicle_plate": "Tokyo 300 あ 12-34"
}
```

### Upload Organization Logo

```http
POST /organizations/{id}/logo
Content-Type: multipart/form-data
Authorization: Bearer <token>

file: <image file (JPEG, PNG, WebP, GIF), max 5MB>
```

**Response:**

```json
{
  "id": "org-uuid",
  "name": "Acme Corp",
  "logo_url": "http://localhost:9000/berth-uploads/organizations/org-uuid/1735123456-abc12-logo.png?X-Amz-Algorithm=...&X-Amz-Expires=3600&...",
  ...
}
```

**Note:** `logo_url` returns a presigned URL valid for 1 hour. S3 key is stored in database, not public URL.

### Get Analytics

```http
GET /analytics/berth-utilization?warehouse_id=uuid&date_from=2025-11-19&date_to=2025-11-25
Authorization: Bearer <token>
```

## Response Codes

- `200 OK`: Success
- `201 Created`: Resource created
- `204 No Content`: Success (no body)
- `400 Bad Request`: Validation error
- `401 Unauthorized`: Missing or invalid token
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `422 Unprocessable Entity`: Business logic error
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server error
- `501 Not Implemented`: Stub endpoint (MVP)

## Error Response Format

```json
{
  "error": "ValidationError",
  "message": "Invalid vehicle plate format",
  "code": "INVALID_PLATE",
  "details": {
    "field": "vehicle_plate",
    "expected": "Tokyo 300 あ 12-34"
  }
}
```

## Versioning

- Current version: `v1`
- Base path includes version: `/v1/*`
- Breaking changes will increment major version: `/v2/*`

## Webhooks

### WMS Cargo Ready

berth-managerment can send webhooks to external WMS systems:

```http
POST <your_wms_endpoint>
Content-Type: application/json
X-berth-managerment-Signature: <hmac_signature>

{
  "event": "cargo.ready",
  "reservation_id": "uuid",
  "cargo_ready": true,
  "staging_location": "Zone A-12",
  "timestamp": "2025-11-25T09:00:00Z"
}
```

## Next Steps

1. **Backend Implementation**:
   - Use NestJS with TypeORM
   - Implement endpoints from OpenAPI spec
   - Add validation decorators
   - Write integration tests

2. **Frontend Integration**:
   - Generate TypeScript client SDK
   - Use TanStack Query for data fetching
   - Implement error handling
   - Add loading states

3. **Testing**:
   - Use Swagger UI for manual testing
   - Write automated API tests (Jest, Supertest)
   - Integration tests for workflows
   - Load testing (k6, Artillery)

4. **Documentation**:
   - Keep OpenAPI spec updated
   - Add more examples
   - Document business logic and constraints
   - Add webhook signature verification docs

## Resources

- [OpenAPI 3.0 Specification](https://swagger.io/specification/)
- [Swagger Editor](https://editor.swagger.io/)
- [Swagger UI](https://swagger.io/tools/swagger-ui/)
- [OpenAPI Generator](https://openapi-generator.tech/)
- [Postman OpenAPI Import](https://learning.postman.com/docs/integrations/available-integrations/working-with-openAPI/)
