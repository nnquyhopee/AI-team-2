# Hướng dẫn gọi API bằng Postman

## 📋 Mục lục
1. [Thiết lập cơ bản](#thiết-lập-cơ-bản)
2. [Các API Endpoints](#các-api-endpoints)
3. [Authentication Flow](#authentication-flow)
4. [Ví dụ chi tiết](#ví-dụ-chi-tiết)

---

## 🔧 Thiết lập cơ bản

### 1. Base URL
```
http://localhost:3000
```

### 2. Tạo Postman Environment (Tùy chọn nhưng khuyến nghị)

1. Click vào **Environments** ở sidebar trái
2. Click **+** để tạo environment mới
3. Đặt tên: `Berth Management - Local`
4. Thêm các biến:
   - `base_url`: `http://localhost:3000`
   - `access_token`: (để trống, sẽ được set tự động)
   - `refresh_token`: (để trống, sẽ được set tự động)

### 3. Cấu hình Collection

1. Tạo Collection mới: **Berth Management API**
2. Trong Collection Settings → Variables:
   - `base_url`: `http://localhost:3000`
3. Trong Collection → Authorization:
   - Type: **Bearer Token**
   - Token: `{{access_token}}`

---

## 📡 Các API Endpoints

### Public Endpoints (Không cần authentication)

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/` | Health check - API đang chạy |
| GET | `/health` | Health check với timestamp |
| POST | `/auth/register` | Đăng ký user mới |
| POST | `/auth/login` | Đăng nhập |
| POST | `/auth/refresh-token` | Refresh access token |

### Protected Endpoints (Cần authentication)

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/auth/me` | Lấy thông tin user hiện tại |
| POST | `/auth/logout` | Đăng xuất |

---

## 🔐 Authentication Flow

### Cách hoạt động:
1. **Login/Register** → Nhận `access_token` và `refresh_token` (trong cookie)
2. **Gọi API bảo vệ** → Gửi `access_token` trong header `Authorization: Bearer <token>`
3. **Token hết hạn** → Dùng `refresh_token` để lấy `access_token` mới

### Token Expiry:
- **Access Token**: 1 giờ (mặc định)
- **Refresh Token**: 7 ngày

---

## 📝 Ví dụ chi tiết

### 1. Health Check

**Request:**
```
GET http://localhost:3000/health
```

**Response:**
```json
{
  "status": "ok",
  "timestamp": "2025-12-25T11:30:00.000Z"
}
```

---

### 2. Đăng ký (Register)

**Request:**
```
POST http://localhost:3000/auth/register
Content-Type: application/json
```

**Body (JSON):**
```json
{
  "email": "driver@example.com",
  "password": "Password123",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+84123456789",
  "role": "driver"
}
```

**Lưu ý về Password:**
- Tối thiểu 8 ký tự
- Phải có chữ hoa, chữ thường và số
- Ví dụ hợp lệ: `Password123`, `MyPass123`

**Các Role có sẵn:**
- `super_admin`
- `org_admin`
- `warehouse_manager`
- `staff`
- `transport_admin`
- `driver` (mặc định)
- `shipper`

**Response:**
```json
{
  "user": {
    "id": "uuid-here",
    "email": "driver@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "role": "driver"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Cấu hình Postman để tự động lưu token:**

1. Trong tab **Tests** của request Register:
```javascript
if (pm.response.code === 201) {
    const jsonData = pm.response.json();
    pm.environment.set("access_token", jsonData.access_token);
    console.log("Access token saved:", jsonData.access_token);
}
```

---

### 3. Đăng nhập (Login)

**Request:**
```
POST http://localhost:3000/auth/login
Content-Type: application/json
```

**Body (JSON):**
```json
{
  "email": "driver@example.com",
  "password": "Password123"
}
```

**Response:**
```json
{
  "user": {
    "id": "uuid-here",
    "email": "driver@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "role": "driver"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Lưu ý:** Refresh token được set tự động trong cookie `refresh_token` (HttpOnly)

**Cấu hình Postman để tự động lưu token:**

1. Trong tab **Tests** của request Login:
```javascript
if (pm.response.code === 200) {
    const jsonData = pm.response.json();
    pm.environment.set("access_token", jsonData.access_token);
    console.log("Access token saved:", jsonData.access_token);
}
```

---

### 4. Lấy thông tin user hiện tại (Get Me)

**Request:**
```
GET http://localhost:3000/auth/me
Authorization: Bearer {{access_token}}
```

**Cách setup trong Postman:**

1. Trong tab **Authorization**:
   - Type: **Bearer Token**
   - Token: `{{access_token}}`

   HOẶC

2. Trong tab **Headers**:
   - Key: `Authorization`
   - Value: `Bearer {{access_token}}`

**Response:**
```json
{
  "id": "uuid-here",
  "email": "driver@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "role": "driver",
  "org_id": null,
  "warehouse_ids": []
}
```

---

### 5. Refresh Token

**Request:**
```
POST http://localhost:3000/auth/refresh-token
Content-Type: application/json
```

**Body (JSON) - Option 1: Gửi trong body**
```json
{
  "refresh_token": "your-refresh-token-here"
}
```

**Body (JSON) - Option 2: Để trống (dùng cookie)**
```json
{}
```

**Lưu ý:** Nếu đã login trước đó, refresh token đã được lưu trong cookie, bạn có thể để body trống.

**Response:**
```json
{
  "access_token": "new-access-token-here",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Cấu hình Postman để tự động cập nhật token:**

1. Trong tab **Tests**:
```javascript
if (pm.response.code === 200) {
    const jsonData = pm.response.json();
    pm.environment.set("access_token", jsonData.access_token);
    console.log("Access token refreshed:", jsonData.access_token);
}
```

---

### 6. Đăng xuất (Logout)

**Request:**
```
POST http://localhost:3000/auth/logout
Authorization: Bearer {{access_token}}
```

**Response:**
```json
{
  "message": "Logged out successfully"
}
```

**Lưu ý:** Logout sẽ xóa refresh token cookie.

---

## 🎯 Best Practices trong Postman

### 1. Sử dụng Environment Variables

Thay vì hardcode URL, dùng biến:
```
{{base_url}}/auth/login
```

### 2. Tự động lưu token sau Login/Register

Thêm script trong tab **Tests**:
```javascript
if (pm.response.code === 200 || pm.response.code === 201) {
    const jsonData = pm.response.json();
    if (jsonData.access_token) {
        pm.environment.set("access_token", jsonData.access_token);
        console.log("✅ Token saved to environment");
    }
}
```

### 3. Pre-request Script để tự động refresh token

Tạo một Pre-request Script ở Collection level để tự động refresh token nếu cần (tùy chọn, phức tạp hơn).

### 4. Tổ chức requests trong folders

```
Berth Management API/
├── Auth/
│   ├── Register
│   ├── Login
│   ├── Get Me
│   ├── Refresh Token
│   └── Logout
├── Health/
│   ├── Health Check
└── ...
```

---

## 🐛 Troubleshooting

### Lỗi 401 Unauthorized
- Kiểm tra token đã hết hạn chưa
- Kiểm tra header `Authorization: Bearer <token>` đã đúng format chưa
- Thử refresh token

### Lỗi 400 Bad Request
- Kiểm tra format JSON trong body
- Kiểm tra các field required
- Kiểm tra validation rules (password, email format, etc.)

### Lỗi 404 Not Found
- Kiểm tra URL endpoint đúng chưa
- Kiểm tra server đang chạy chưa (`http://localhost:3000`)

### Lỗi Connection Refused
- Đảm bảo NestJS app đang chạy: `pnpm dev:api`
- Kiểm tra port 3000 có bị chiếm không

---

## 📚 Tài liệu tham khảo

- [NestJS Documentation](https://docs.nestjs.com/)
- [Postman Documentation](https://learning.postman.com/docs/)
- [JWT Authentication](https://jwt.io/)

---

## 🔄 Workflow đề xuất

1. **Bắt đầu:**
   - Gọi `GET /health` để kiểm tra API đang chạy

2. **Đăng ký/Đăng nhập:**
   - `POST /auth/register` hoặc `POST /auth/login`
   - Lưu `access_token` vào environment

3. **Gọi API bảo vệ:**
   - `GET /auth/me` với Bearer token

4. **Khi token hết hạn:**
   - `POST /auth/refresh-token` để lấy token mới

5. **Kết thúc:**
   - `POST /auth/logout` để đăng xuất

---

**Chúc bạn test API thành công! 🚀**

