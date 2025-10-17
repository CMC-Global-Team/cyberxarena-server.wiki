# 🗄️ Database Schema - CyberX Arena Server

## 📋 Tổng quan Database

CyberX Arena sử dụng MySQL database để lưu trữ dữ liệu. Database được thiết kế với các bảng có mối quan hệ rõ ràng và đảm bảo tính toàn vẹn dữ liệu.

### Database Connection
```
Host: switchyard.proxy.rlwy.net
Port: 24392
Database: railway
Username: root
Password: KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB
```

## 🏗️ Database Schema Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│    Customer     │    │     Account    │    │    Computer     │
│                 │    │                 │    │                 │
│ customer_id (PK)│◄───┤ customer_id (FK)│    │ computer_id (PK)│
│ customer_name   │    │ account_id (PK) │    │ computer_name   │
│ phone_number    │    │ username        │    │ specifications  │
│ membership_card │    │ password        │    │ ip_address      │
│ balance         │    │                 │    │ price_per_hour  │
│ registration_date│   │                 │    │ status          │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                                                      │
         │                                                      │
         │ 1:N                                                  │ 1:N
         │                                                      │
         ▼                                                      ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│     Session     │    │      Sale       │    │  Session_Price   │
│                 │    │                 │    │                 │
│ session_id (PK) │    │ sale_id (PK)    │    │ session_id (PK) │
│ customer_id (FK)│◄───┤ customer_id (FK)│    │ total_amount    │
│ computer_id (FK)│    │ sale_date       │    │                 │
│ start_time      │    │ discount_type   │    │                 │
│ end_time        │    │ discount        │    │                 │
│                 │    │ payment_method  │    │                 │
│                 │    │ note            │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                │ 1:N
                                │
                                ▼
                    ┌─────────────────┐    ┌─────────────────┐
                    │   Sale_Detail   │    │     Product     │
                    │                 │    │                 │
                    │ sale_detail_id  │    │ item_id (PK)    │
                    │ sale_id (FK)    │◄───┤ item_name      │
                    │ item_id (FK)    │    │ item_category   │
                    │ quantity        │    │ price           │
                    │                 │    │ stock            │
                    │                 │    │ supplier_name    │
                    └─────────────────┘    └─────────────────┘
```

## 📊 Chi tiết các bảng

### 1. Customer Table
Lưu trữ thông tin khách hàng.

```sql
CREATE TABLE `customer` (
  `customer_id` int NOT NULL AUTO_INCREMENT,
  `customer_name` varchar(100) NOT NULL,
  `phone_number` varchar(15) DEFAULT NULL,
  `membership_card` varchar(50) DEFAULT NULL,
  `balance` decimal(12,2) DEFAULT 0.00,
  `registration_date` datetime DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (`customer_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `customer_id`: Primary key, auto increment
- `customer_name`: Tên khách hàng (required)
- `phone_number`: Số điện thoại (optional)
- `membership_card`: Mã thẻ thành viên (optional)
- `balance`: Số dư tài khoản (default: 0.00)
- `registration_date`: Ngày đăng ký (auto-generated)

### 2. Account Table
Lưu trữ thông tin đăng nhập của khách hàng.

```sql
CREATE TABLE `account` (
  `account_id` INT NOT NULL AUTO_INCREMENT,
  `customer_id` INT NOT NULL,
  `username` VARCHAR(50) NOT NULL UNIQUE,
  `password` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`account_id`),
  CONSTRAINT `account_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customer` (`customer_id`)
    ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `account_id`: Primary key, auto increment
- `customer_id`: Foreign key to customer table
- `username`: Tên đăng nhập (unique)
- `password`: Mật khẩu (hashed)

### 3. Computer Table
Lưu trữ thông tin máy tính.

```sql
CREATE TABLE `computer` (
  `computer_id` int NOT NULL AUTO_INCREMENT,
  `computer_name` varchar(50) NOT NULL,
  `specifications` varchar(200) NOT NULL,
  `ip_address` varchar(20) NOT NULL,
  `price_per_hour` decimal(10,2) NOT NULL,
  `status` enum('Available','In Use','Broken') DEFAULT 'Available',
  PRIMARY KEY (`computer_id`),
  UNIQUE KEY `computer_name` (`computer_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `computer_id`: Primary key, auto increment
- `computer_name`: Tên máy tính (unique)
- `specifications`: Thông số kỹ thuật
- `ip_address`: Địa chỉ IP
- `price_per_hour`: Giá theo giờ
- `status`: Trạng thái máy (Available, In Use, Broken)

### 4. Session Table
Lưu trữ thông tin phiên sử dụng máy tính.

```sql
CREATE TABLE `session` (
  `session_id` int NOT NULL AUTO_INCREMENT,
  `customer_id` int NOT NULL,
  `computer_id` int NOT NULL,
  `start_time` datetime NOT NULL,
  `end_time` datetime DEFAULT NULL,
  PRIMARY KEY (`session_id`),
  KEY `customer_id` (`customer_id`),
  KEY `computer_id` (`computer_id`),
  CONSTRAINT `session_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customer` (`customer_id`),
  CONSTRAINT `session_ibfk_2` FOREIGN KEY (`computer_id`) REFERENCES `computer` (`computer_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `session_id`: Primary key, auto increment
- `customer_id`: Foreign key to customer table
- `computer_id`: Foreign key to computer table
- `start_time`: Thời gian bắt đầu
- `end_time`: Thời gian kết thúc (null nếu đang sử dụng)

### 5. Session_Price Table
Lưu trữ tổng tiền của mỗi phiên sử dụng.

```sql
CREATE TABLE `session_price` (
  `session_id` int NOT NULL,
  `total_amount` DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (`session_id`),
  CONSTRAINT `session_price_ibfk_1` FOREIGN KEY (`session_id`) REFERENCES `session` (`session_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `session_id`: Primary key, foreign key to session table
- `total_amount`: Tổng tiền của phiên sử dụng

### 6. Product Table
Lưu trữ thông tin sản phẩm bán hàng.

```sql
CREATE TABLE `item` (
  `item_id` int NOT NULL AUTO_INCREMENT,
  `item_name` varchar(100) NOT NULL,
  `item_category` varchar(50) DEFAULT NULL,
  `price` decimal(10,2) NOT NULL,
  `stock` int DEFAULT 0,
  `supplier_name` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`item_id`),
  UNIQUE KEY `item_name` (`item_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `item_id`: Primary key, auto increment
- `item_name`: Tên sản phẩm (unique)
- `item_category`: Danh mục sản phẩm
- `price`: Giá sản phẩm
- `stock`: Số lượng tồn kho
- `supplier_name`: Tên nhà cung cấp

### 7. Sale Table
Lưu trữ thông tin hóa đơn bán hàng.

```sql
CREATE TABLE `sale` (
  `sale_id` int NOT NULL AUTO_INCREMENT,
  `customer_id` int NOT NULL,
  `sale_date` datetime DEFAULT current_timestamp(),
  `discount_type` enum('Percentage', 'Flat') default 'Flat',
  `discount` decimal(10,2) DEFAULT 0.00,
  `payment_method` varchar(50) not null,
  `note` varchar(200) DEFAULT NULL,
  PRIMARY KEY (`sale_id`),
  KEY `customer_id` (`customer_id`),
  CONSTRAINT `sale_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customer` (`customer_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `sale_id`: Primary key, auto increment
- `customer_id`: Foreign key to customer table
- `sale_date`: Ngày bán hàng (auto-generated)
- `discount_type`: Loại giảm giá (Percentage, Flat)
- `discount`: Số tiền giảm giá
- `payment_method`: Phương thức thanh toán
- `note`: Ghi chú

### 8. Sale_Detail Table
Lưu trữ chi tiết các sản phẩm trong hóa đơn.

```sql
CREATE TABLE `sale_detail` (
  `sale_detail_id` int NOT NULL AUTO_INCREMENT,
  `sale_id` int NOT NULL,
  `item_id` int NOT NULL,
  `quantity` int NOT NULL CHECK (`quantity` > 0),
  PRIMARY KEY (`sale_detail_id`),
  KEY `bill_id` (`sale_id`),
  KEY `item_id` (`item_id`),
  CONSTRAINT `sale_detail_ibfk_1` FOREIGN KEY (`sale_id`) REFERENCES `sale` (`sale_id`),
  CONSTRAINT `sale_detail_ibfk_2` FOREIGN KEY (`item_id`) REFERENCES `item` (`item_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `sale_detail_id`: Primary key, auto increment
- `sale_id`: Foreign key to sale table
- `item_id`: Foreign key to item table
- `quantity`: Số lượng (phải > 0)

### 9. Revenue Table
Lưu trữ báo cáo doanh thu.

```sql
CREATE TABLE `revenue` (
  `revenue_id` int NOT NULL AUTO_INCREMENT,
  `date` datetime NOT NULL,
  `computer_usage_revenue` decimal(10,2) NOT NULL,
  `sales_revenue` decimal(10,2) NOT NULL,
  `operating_expense` decimal(10,2) NOT NULL,
  PRIMARY KEY (`revenue_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Columns:**
- `revenue_id`: Primary key, auto increment
- `date`: Ngày báo cáo
- `computer_usage_revenue`: Doanh thu từ sử dụng máy tính
- `sales_revenue`: Doanh thu từ bán hàng
- `operating_expense`: Chi phí vận hành

## 🔗 Relationships

### One-to-Many Relationships
1. **Customer → Account**: Một khách hàng có một tài khoản đăng nhập
2. **Customer → Session**: Một khách hàng có nhiều phiên sử dụng
3. **Customer → Sale**: Một khách hàng có nhiều hóa đơn bán hàng
4. **Computer → Session**: Một máy tính có nhiều phiên sử dụng
5. **Sale → Sale_Detail**: Một hóa đơn có nhiều chi tiết sản phẩm
6. **Product → Sale_Detail**: Một sản phẩm có thể trong nhiều chi tiết hóa đơn

### One-to-One Relationships
1. **Session → Session_Price**: Một phiên sử dụng có một bản ghi giá

## 📈 Indexes

### Primary Indexes
- Tất cả các bảng đều có primary key index

### Unique Indexes
- `customer.computer_name`: Đảm bảo tên máy tính duy nhất
- `item.item_name`: Đảm bảo tên sản phẩm duy nhất
- `account.username`: Đảm bảo username duy nhất

### Foreign Key Indexes
- `session.customer_id`: Index cho foreign key
- `session.computer_id`: Index cho foreign key
- `sale.customer_id`: Index cho foreign key
- `sale_detail.sale_id`: Index cho foreign key
- `sale_detail.item_id`: Index cho foreign key

## 🔒 Constraints

### Check Constraints
- `sale_detail.quantity > 0`: Số lượng phải lớn hơn 0

### Foreign Key Constraints
- Tất cả foreign keys đều có constraints để đảm bảo referential integrity
- Cascade delete cho `account.customer_id`

### Enum Constraints
- `computer.status`: Chỉ cho phép 'Available', 'In Use', 'Broken'
- `sale.discount_type`: Chỉ cho phép 'Percentage', 'Flat'

## 📊 Sample Data

### Customer Sample Data
```sql
INSERT INTO `customer` (`customer_name`, `phone_number`, `membership_card`, `balance`) VALUES
('Nguyễn Văn A', '0123456789', 'VIP001', 50000.00),
('Trần Thị B', '0987654321', 'VIP002', 75000.00),
('Lê Văn C', '0369852147', NULL, 0.00);
```

### Computer Sample Data
```sql
INSERT INTO `computer` (`computer_name`, `specifications`, `ip_address`, `price_per_hour`, `status`) VALUES
('PC-001', 'Intel i7-10700K, 16GB RAM, RTX 3060', '192.168.1.100', 15000.00, 'Available'),
('PC-002', 'Intel i5-10400F, 8GB RAM, GTX 1660', '192.168.1.101', 12000.00, 'In Use'),
('PC-003', 'AMD Ryzen 5 3600, 16GB RAM, RTX 2060', '192.168.1.102', 13000.00, 'Available');
```

### Product Sample Data
```sql
INSERT INTO `item` (`item_name`, `item_category`, `price`, `stock`, `supplier_name`) VALUES
('Coca Cola', 'Đồ uống', 15000.00, 50, 'Coca Cola Vietnam'),
('Pepsi', 'Đồ uống', 15000.00, 45, 'PepsiCo Vietnam'),
('Snack Khoai Tây', 'Đồ ăn vặt', 20000.00, 30, 'Snack Company'),
('Nước Suối', 'Đồ uống', 10000.00, 100, 'Water Company');
```

## 🔧 Database Maintenance

### Backup Strategy
- **Daily Backup**: Full backup vào 2:00 AM
- **Weekly Backup**: Compressed backup lưu trữ 4 tuần
- **Monthly Backup**: Archive backup lưu trữ 12 tháng

### Performance Optimization
- **Index Maintenance**: Rebuild indexes hàng tuần
- **Statistics Update**: Cập nhật statistics hàng ngày
- **Query Optimization**: Monitor slow queries

### Monitoring
- **Connection Pool**: Monitor active connections
- **Disk Space**: Monitor database size
- **Query Performance**: Monitor slow queries

## 🚀 Migration Scripts

### Flyway Migration
Database migrations được quản lý bằng Flyway trong thư mục `src/main/resources/db/migration/`.

**Migration Files:**
- `V1__Create_initial_tables.sql`: Tạo các bảng cơ bản
- `V2__Add_indexes.sql`: Thêm indexes
- `V3__Insert_sample_data.sql`: Dữ liệu mẫu

---

*Cập nhật lần cuối: $(date)*
