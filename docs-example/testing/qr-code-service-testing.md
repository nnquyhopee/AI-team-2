# Hướng dẫn Test QR Code Service

## 1. Unit Tests (Jest)

### Chạy tests

```bash
# Chạy tất cả tests
cd apps/api
pnpm test

# Chạy chỉ QR code service tests
pnpm test qr-code.service.spec

# Chạy với watch mode
pnpm test:watch qr-code.service.spec

# Chạy với coverage
pnpm test:cov qr-code.service.spec
```

### Các test cases hiện có:

1. ✅ `generateReservationQr` - Tạo QR code base64 data URL
2. ✅ `verifyQrData` - Verify QR code data với token hợp lệ
3. ✅ `verifyQrData` - Reject token không hợp lệ
4. ✅ `verifyQrData` - Reject data bị tamper
5. ✅ `generateVerificationToken` - Generate consistent tokens

---

## 2. Test với Postman

### Bước 1: Setup môi trường

1. **Start API server:**
   ```bash
   cd apps/api
   pnpm dev
   ```

2. **Đảm bảo có biến môi trường:**
   ```env
   QR_CODE_SECRET=your-secret-key-at-least-32-characters-long
   ```

3. **Lấy JWT token:**
   - Login qua `/auth/login` endpoint
   - Copy token để dùng trong các request sau

### Bước 2: Tạo và Confirm Reservation để có QR Code

**Request 1: Tạo Reservation**
```http
POST http://localhost:3000/v1/reservations
Authorization: Bearer <your-jwt-token>
Content-Type: application/json

{
  "warehouse_id": "your-warehouse-uuid",
  "scheduled_date": "2025-01-15",
  "scheduled_start_time": "09:00:00",
  "scheduled_end_time": "10:00:00",
  "reservation_type": "inbound",
  "temperature_zone": "ambient"
}
```

**Response:** Sẽ có `id` của reservation (ví dụ: `reservation-uuid`)

**Request 2: Confirm Reservation (QR code được tạo ở đây)**
```http
POST http://localhost:3000/v1/reservations/{reservation-id}/confirm
Authorization: Bearer <your-jwt-token>
Content-Type: application/json

{
  "berth_id": "optional-berth-uuid"
}
```

**Response:**
```json
{
  "id": "reservation-uuid",
  "reservation_number": "WH01-20250115-0001",
  "status": "confirmed",
  "qr_code": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
  ...
}
```

**Lưu ý:** `qr_code` chỉ có khi reservation được confirm!

### Bước 3: Lấy QR Code từ Reservation

**Request:**
```http
GET http://localhost:3000/v1/reservations/{reservation-id}
Authorization: Bearer <your-jwt-token>
```

**Response:** Sẽ có field `qr_code` nếu reservation đã được confirm.

### Bước 4: Decode và Verify QR Code Data

QR code chứa JSON data với format:
```json
{
  "reservationId": "reservation-uuid",
  "reservationNumber": "WH01-20250115-0001",
  "warehouseId": "warehouse-uuid",
  "scheduledDate": "2025-01-15T00:00:00.000Z",
  "generatedAt": 1736841600000,
  "verificationToken": "abc123..."
}
```

**Cách decode:**
1. Copy `qr_code` từ response (bỏ phần `data:image/png;base64,`)
2. Decode base64 để lấy JSON string
3. Parse JSON để lấy data

**Hoặc dùng endpoint test verify (xem bên dưới)**

### Bước 5: Test Check-in với QR Scan

**Request:**
```http
POST http://localhost:3000/v1/operations/check-in
Authorization: Bearer <your-jwt-token>
Content-Type: application/json

{
  "reservation_id": "reservation-uuid",
  "timestamp": "2025-01-15T08:55:00Z",
  "method": "qr_scan",
  "gate_id": "gate-1",
  "vehicle_plate": "Tokyo 300 あ 12-34"
}
```

**Response:**
```json
{
  "reservation": { ... },
  "message": "Check-in successful. Please proceed to assigned berth.",
  "timestamp": "2025-01-15T08:55:00Z"
}
```

---

## 3. Test Endpoint để Verify QR Code

✅ **Endpoint đã được thêm:** `POST /v1/reservations/verify-qr`

**Request:**
```http
POST http://localhost:3000/v1/reservations/verify-qr
Authorization: Bearer <your-jwt-token>
Content-Type: application/json

{
  "qrData": {
    "reservationId": "reservation-uuid",
    "reservationNumber": "WH01-20250115-0001",
    "warehouseId": "warehouse-uuid",
    "scheduledDate": "2025-01-15T00:00:00.000Z",
    "generatedAt": 1736841600000,
    "verificationToken": "abc123..."
  }
}
```

**Response (Valid QR):**
```json
{
  "valid": true,
  "message": "QR code is valid"
}
```

**Response (Invalid QR):**
```json
{
  "valid": false,
  "message": "QR code verification failed. Data may have been tampered with."
}
```

**Cách lấy QR Data để test:**
1. Confirm reservation để có QR code
2. Decode QR code image (base64) để lấy JSON data
3. Copy JSON data vào request body
4. Test với:
   - ✅ Valid token → `valid: true`
   - ✅ Invalid token → `valid: false`
   - ✅ Tampered data → `valid: false`

---

## 4. Test Cases với Postman

### Test Case 1: Generate QR Code
- ✅ Tạo reservation → Confirm → Kiểm tra có `qr_code` trong response

### Test Case 2: QR Code Format
- ✅ Kiểm tra `qr_code` bắt đầu với `data:image/png;base64,`
- ✅ Decode base64 thành image được

### Test Case 3: QR Code Data Structure
- ✅ Decode QR code → Parse JSON → Kiểm tra có đủ các fields:
  - `reservationId`
  - `reservationNumber`
  - `warehouseId`
  - `scheduledDate`
  - `generatedAt`
  - `verificationToken`

### Test Case 4: Verify QR Code
- ✅ Gửi QR data hợp lệ → Nhận `valid: true`
- ✅ Gửi QR data với token sai → Nhận `valid: false`
- ✅ Gửi QR data bị tamper → Nhận `valid: false`
- ✅ Endpoint: `POST /v1/reservations/verify-qr`

### Test Case 5: Check-in với QR Scan
- ✅ Check-in với `method: "qr_scan"` → Thành công
- ✅ Kiểm tra reservation status chuyển sang `arrived_at_gate`

---

## 5. Tools hữu ích

### Decode Base64 QR Code Image
- Online: https://base64.guru/converter/decode/image
- Hoặc dùng Node.js:
  ```javascript
  const base64 = "iVBORw0KGgo..."; // từ qr_code field
  const buffer = Buffer.from(base64, 'base64');
  require('fs').writeFileSync('qr.png', buffer);
  ```

### Decode QR Code Content
- Dùng thư viện `qrcode-reader` hoặc online QR decoder
- Hoặc scan QR code image bằng phone app

### Postman Collection
Tạo collection với các requests:
1. Login
2. Create Reservation
3. Confirm Reservation (get QR code)
4. Get Reservation (verify QR code exists)
5. Verify QR Code (nếu có endpoint)
6. Check-in với QR scan

---

## 6. Troubleshooting

### QR code không được tạo
- ✅ Kiểm tra reservation đã được confirm chưa (QR chỉ tạo khi confirm)
- ✅ Kiểm tra `QR_CODE_SECRET` trong env
- ✅ Kiểm tra logs để xem có lỗi không

### QR code decode không được
- ✅ Kiểm tra format: phải bắt đầu với `data:image/png;base64,`
- ✅ Bỏ phần prefix khi decode base64

### Verify QR code fail
- ✅ Kiểm tra `verificationToken` có đúng không
- ✅ Kiểm tra data không bị thay đổi (tamper)
- ✅ Kiểm tra `QR_CODE_SECRET` phải giống lúc generate

---

## 7. Environment Variables

```env
# Required for QR code generation
QR_CODE_SECRET=your-secret-key-at-least-32-characters-long-for-security
```

**Lưu ý:** Secret này phải giống nhau giữa generate và verify!

