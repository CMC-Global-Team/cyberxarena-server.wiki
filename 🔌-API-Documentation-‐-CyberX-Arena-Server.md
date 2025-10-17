# 🔌 API Documentation - CyberX Arena Server

## 📋 Tổng quan API

CyberX Arena Server cung cấp RESTful API để quản lý quán internet. Tất cả API endpoints đều sử dụng JSON format và tuân theo REST conventions.

### Base URL
```
Production: https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1
Development: http://localhost:8080/api/v1
```

### Authentication
Hệ thống sử dụng JWT (JSON Web Token) để authentication. Token phải được gửi trong header:
```
Authorization: Bearer <jwt_token>
```

## 🔐 Authentication APIs

### POST /auth/login
Đăng nhập và nhận JWT token.

**Request:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400000,
  "user": {
    "accountId": 1,
    "customerId": 1,
    "username": "john_doe",
    "customerName": "John Doe"
  }
}
```

**Status Codes:**
- `200 OK`: Login thành công
- `401 Unauthorized`: Sai username/password
- `400 Bad Request`: Dữ liệu không hợp lệ

### POST /auth/register
Đăng ký tài khoản mới.

**Request:**
```json
{
  "customerName": "string",
  "phoneNumber": "string",
  "username": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "accountId": 1,
  "customerId": 1,
  "username": "john_doe",
  "customerName": "John Doe",
  "phoneNumber": "0123456789",
  "registrationDate": "2024-01-01T00:00:00Z"
}
```

## 💻 Computer Management APIs

### GET /computers
Lấy danh sách máy tính với pagination và filtering.

**Query Parameters:**
- `name` (optional): Tên máy tính
- `ip` (optional): IP address
- `status` (optional): Trạng thái (Available, In Use, Broken)
- `page` (optional): Số trang (default: 0)
- `size` (optional): Số lượng per page (default: 20)
- `sort` (optional): Sắp xếp (default: computerId,asc)

**Response:**
```json
{
  "content": [
    {
      "computerId": 1,
      "computerName": "PC-001",
      "specifications": "Intel i7, 16GB RAM, RTX 3060",
      "ipAddress": "192.168.1.100",
      "pricePerHour": 15000.00,
      "status": "Available"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20,
    "sort": {
      "sorted": true,
      "unsorted": false
    }
  },
  "totalElements": 1,
  "totalPages": 1,
  "first": true,
  "last": true,
  "numberOfElements": 1
}
```

### POST /computers
Tạo máy tính mới.

**Request:**
```json
{
  "computerName": "PC-002",
  "specifications": "Intel i5, 8GB RAM, GTX 1660",
  "ipAddress": "192.168.1.101",
  "pricePerHour": 12000.00,
  "status": "Available"
}
```

**Response:**
```json
{
  "computerId": 2,
  "computerName": "PC-002",
  "specifications": "Intel i5, 8GB RAM, GTX 1660",
  "ipAddress": "192.168.1.101",
  "pricePerHour": 12000.00,
  "status": "Available"
}
```

### PUT /computers/{id}
Cập nhật thông tin máy tính.

**Path Parameters:**
- `id`: ID của máy tính

**Request:**
```json
{
  "computerName": "PC-002-Updated",
  "specifications": "Intel i5, 16GB RAM, GTX 1660",
  "ipAddress": "192.168.1.101",
  "pricePerHour": 13000.00,
  "status": "In Use"
}
```

### DELETE /computers/{id}
Xóa máy tính.

**Path Parameters:**
- `id`: ID của máy tính

**Response:**
- `204 No Content`: Xóa thành công
- `404 Not Found`: Không tìm thấy máy tính

## ⏰ Session Management APIs

### GET /sessions
Lấy danh sách phiên sử dụng.

**Query Parameters:**
- `customerId` (optional): ID khách hàng
- `computerId` (optional): ID máy tính
- `status` (optional): Trạng thái (Active, Completed)
- `page` (optional): Số trang
- `size` (optional): Số lượng per page

**Response:**
```json
{
  "content": [
    {
      "sessionId": 1,
      "customerId": 1,
      "computerId": 1,
      "startTime": "2024-01-01T10:00:00Z",
      "endTime": null,
      "status": "Active",
      "totalAmount": 0.00
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20
  },
  "totalElements": 1,
  "totalPages": 1
}
```

### POST /sessions
Bắt đầu phiên sử dụng mới.

**Request:**
```json
{
  "customerId": 1,
  "computerId": 1
}
```

**Response:**
```json
{
  "sessionId": 1,
  "customerId": 1,
  "computerId": 1,
  "startTime": "2024-01-01T10:00:00Z",
  "endTime": null,
  "status": "Active",
  "totalAmount": 0.00
}
```

### PUT /sessions/{id}/end
Kết thúc phiên sử dụng.

**Path Parameters:**
- `id`: ID của phiên sử dụng

**Response:**
```json
{
  "sessionId": 1,
  "customerId": 1,
  "computerId": 1,
  "startTime": "2024-01-01T10:00:00Z",
  "endTime": "2024-01-01T12:00:00Z",
  "status": "Completed",
  "totalAmount": 30000.00
}
```

## 👥 Customer Management APIs

### GET /customers
Lấy danh sách khách hàng.

**Query Parameters:**
- `name` (optional): Tên khách hàng
- `phoneNumber` (optional): Số điện thoại
- `page` (optional): Số trang
- `size` (optional): Số lượng per page

**Response:**
```json
{
  "content": [
    {
      "customerId": 1,
      "customerName": "John Doe",
      "phoneNumber": "0123456789",
      "membershipCard": "VIP001",
      "balance": 50000.00,
      "registrationDate": "2024-01-01T00:00:00Z"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20
  },
  "totalElements": 1,
  "totalPages": 1
}
```

### POST /customers
Tạo khách hàng mới.

**Request:**
```json
{
  "customerName": "Jane Smith",
  "phoneNumber": "0987654321",
  "membershipCard": "VIP002",
  "balance": 0.00
}
```

### GET /customers/{id}
Lấy thông tin chi tiết khách hàng.

**Path Parameters:**
- `id`: ID của khách hàng

**Response:**
```json
{
  "customerId": 1,
  "customerName": "John Doe",
  "phoneNumber": "0123456789",
  "membershipCard": "VIP001",
  "balance": 50000.00,
  "registrationDate": "2024-01-01T00:00:00Z",
  "sessions": [
    {
      "sessionId": 1,
      "computerId": 1,
      "startTime": "2024-01-01T10:00:00Z",
      "endTime": "2024-01-01T12:00:00Z",
      "totalAmount": 30000.00
    }
  ]
}
```

## 🛒 Sales Management APIs

### GET /sales
Lấy danh sách hóa đơn bán hàng.

**Query Parameters:**
- `customerId` (optional): ID khách hàng
- `dateFrom` (optional): Từ ngày (yyyy-MM-dd)
- `dateTo` (optional): Đến ngày (yyyy-MM-dd)
- `page` (optional): Số trang
- `size` (optional): Số lượng per page

**Response:**
```json
{
  "content": [
    {
      "saleId": 1,
      "customerId": 1,
      "saleDate": "2024-01-01T14:00:00Z",
      "discountType": "Percentage",
      "discount": 10.00,
      "paymentMethod": "Cash",
      "note": "Khách hàng VIP",
      "totalAmount": 45000.00,
      "items": [
        {
          "itemId": 1,
          "itemName": "Coca Cola",
          "quantity": 2,
          "price": 15000.00,
          "subtotal": 30000.00
        }
      ]
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20
  },
  "totalElements": 1,
  "totalPages": 1
}
```

### POST /sales
Tạo hóa đơn bán hàng mới.

**Request:**
```json
{
  "customerId": 1,
  "discountType": "Percentage",
  "discount": 10.00,
  "paymentMethod": "Cash",
  "note": "Khách hàng VIP",
  "items": [
    {
      "itemId": 1,
      "quantity": 2
    },
    {
      "itemId": 2,
      "quantity": 1
    }
  ]
}
```

## 📊 Revenue & Reports APIs

### GET /revenue/daily
Lấy báo cáo doanh thu theo ngày.

**Query Parameters:**
- `date` (required): Ngày báo cáo (yyyy-MM-dd)

**Response:**
```json
{
  "date": "2024-01-01",
  "computerUsageRevenue": 150000.00,
  "salesRevenue": 75000.00,
  "operatingExpense": 50000.00,
  "netRevenue": 175000.00,
  "sessionCount": 10,
  "saleCount": 5
}
```

### GET /revenue/monthly
Lấy báo cáo doanh thu theo tháng.

**Query Parameters:**
- `year` (required): Năm (yyyy)
- `month` (required): Tháng (1-12)

**Response:**
```json
{
  "year": 2024,
  "month": 1,
  "computerUsageRevenue": 4500000.00,
  "salesRevenue": 2250000.00,
  "operatingExpense": 1500000.00,
  "netRevenue": 5250000.00,
  "sessionCount": 300,
  "saleCount": 150,
  "dailyBreakdown": [
    {
      "date": "2024-01-01",
      "revenue": 175000.00
    }
  ]
}
```

## 🚨 Error Handling

### Error Response Format
```json
{
  "timestamp": "2024-01-01T10:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/v1/computers",
  "details": [
    {
      "field": "computerName",
      "message": "Computer name is required"
    }
  ]
}
```

### Common Error Codes
- `400 Bad Request`: Dữ liệu request không hợp lệ
- `401 Unauthorized`: Chưa đăng nhập hoặc token hết hạn
- `403 Forbidden`: Không có quyền truy cập
- `404 Not Found`: Không tìm thấy resource
- `409 Conflict`: Xung đột dữ liệu (ví dụ: tên máy tính đã tồn tại)
- `500 Internal Server Error`: Lỗi server

## 🔒 Security Headers

### Required Headers
```
Content-Type: application/json
Authorization: Bearer <jwt_token>
```

### Optional Headers
```
X-Request-ID: <unique_request_id>
X-Client-Version: <client_version>
```

## 📝 Rate Limiting

- **Authentication endpoints**: 5 requests/minute per IP
- **General API endpoints**: 100 requests/minute per authenticated user
- **Report endpoints**: 10 requests/minute per authenticated user

## 🧪 Testing APIs

### Postman Collection
Import collection từ: `docs/api/CyberX_Arena_API.postman_collection.json`

### cURL Examples

**Login:**
```bash
curl -X POST https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "password"}'
```

**Get Computers:**
```bash
curl -X GET https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/computers \
  -H "Authorization: Bearer <jwt_token>"
```

---

*Cập nhật lần cuối: $(date)*
