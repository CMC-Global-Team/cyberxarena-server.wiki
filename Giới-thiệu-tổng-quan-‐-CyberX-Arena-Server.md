# 🏠 Giới thiệu tổng quan - CyberX Arena Server

## 🎯 Tổng quan về dự án

**CyberX Arena** là một hệ thống quản lý quán internet hiện đại, được thiết kế để tự động hóa và tối ưu hóa các hoạt động kinh doanh của quán net. Hệ thống cung cấp giải pháp toàn diện cho việc quản lý máy tính, khách hàng, phiên sử dụng và doanh thu.

## 🌟 Tính năng chính

### 💻 Quản lý máy tính
- **Theo dõi trạng thái**: Available, In Use, Broken
- **Quản lý cấu hình**: Thông số kỹ thuật, IP address
- **Định giá**: Giá theo giờ cho từng máy
- **Monitoring**: Theo dõi real-time trạng thái máy

### 👥 Quản lý khách hàng
- **Thông tin cá nhân**: Tên, số điện thoại, thẻ thành viên
- **Tài khoản**: Username/password với mã hóa bảo mật
- **Số dư**: Quản lý số dư tài khoản khách hàng
- **Lịch sử**: Theo dõi lịch sử sử dụng dịch vụ

### ⏰ Quản lý phiên sử dụng
- **Bắt đầu/kết thúc**: Tự động tính toán thời gian sử dụng
- **Tính phí**: Tự động tính toán chi phí dựa trên thời gian
- **Liên kết**: Kết nối khách hàng với máy tính
- **Báo cáo**: Thống kê chi tiết về phiên sử dụng

### 🛒 Quản lý bán hàng
- **Sản phẩm**: Quản lý danh mục sản phẩm (nước uống, snack, etc.)
- **Hóa đơn**: Tạo và quản lý hóa đơn bán hàng
- **Giảm giá**: Hỗ trợ giảm giá theo % hoặc số tiền cố định
- **Thanh toán**: Nhiều phương thức thanh toán

### 📊 Báo cáo doanh thu
- **Doanh thu máy tính**: Thống kê doanh thu từ việc sử dụng máy
- **Doanh thu bán hàng**: Thống kê doanh thu từ việc bán sản phẩm
- **Chi phí vận hành**: Theo dõi chi phí vận hành
- **Báo cáo tổng hợp**: Dashboard tổng quan về tình hình kinh doanh

## 🛠️ Công nghệ sử dụng

### Backend Framework
- **Spring Boot 3.2.0**: Framework chính cho backend
- **Java 17**: Ngôn ngữ lập trình
- **Maven**: Quản lý dependencies

### Database & ORM
- **MySQL**: Database chính
- **Spring Data JPA**: ORM framework
- **Hibernate**: JPA implementation
- **Flyway**: Database migration

### Security & Authentication
- **Spring Security**: Framework bảo mật
- **JWT**: JSON Web Token cho authentication
- **BCrypt**: Mã hóa password

### Development Tools
- **MapStruct**: Object mapping
- **Lombok**: Code generation
- **Validation**: Input validation
- **Testing**: JUnit 5 + Mockito

## 🏗️ Kiến trúc hệ thống

Hệ thống được xây dựng theo **Clean Architecture** với các layer:

```
┌─────────────────────────────────────┐
│           Presentation Layer        │
│        (Controllers/REST API)      │
├─────────────────────────────────────┤
│           Business Layer            │
│           (Services)                │
├─────────────────────────────────────┤
│           Data Access Layer         │
│         (Repositories)              │
├─────────────────────────────────────┤
│           Database Layer            │
│            (MySQL)                  │
└─────────────────────────────────────┘
```

## 🌐 Deployment

### Production Environment
- **Server**: Deployed trên Vercel
- **URL**: https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/
- **Database**: MySQL trên Railway
- **Domain**: Custom domain có thể được cấu hình

### Database Connection
```
Host: switchyard.proxy.rlwy.net
Port: 24392
Database: railway
Username: root
Password: KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB
```

## 📈 Lợi ích của hệ thống

### 🎯 Cho chủ quán net
- **Tự động hóa**: Giảm thiểu công việc thủ công
- **Tối ưu hóa**: Quản lý hiệu quả tài nguyên
- **Báo cáo**: Thống kê chi tiết để ra quyết định
- **Bảo mật**: Hệ thống bảo mật cao

### 👤 Cho khách hàng
- **Tiện lợi**: Đăng nhập và sử dụng dễ dàng
- **Minh bạch**: Theo dõi thời gian và chi phí
- **Linh hoạt**: Nhiều phương thức thanh toán
- **Thành viên**: Hệ thống thẻ thành viên

## 🚀 Roadmap

### Phase 1 ✅ (Hoàn thành)
- [x] Cơ bản quản lý máy tính
- [x] Quản lý khách hàng và tài khoản
- [x] Hệ thống phiên sử dụng
- [x] API REST cơ bản

### Phase 2 🔄 (Đang phát triển)
- [ ] Quản lý sản phẩm và bán hàng
- [ ] Hệ thống báo cáo doanh thu
- [ ] Dashboard admin
- [ ] Mobile app

### Phase 3 📋 (Kế hoạch)
- [ ] Tích hợp thanh toán online
- [ ] Hệ thống thông báo
- [ ] Analytics nâng cao
- [ ] Multi-tenant support

## 📞 Liên hệ & Hỗ trợ

- **Developer**: Phạm Thắng
- **Email**: phamthangph13@gmail.com
- **GitHub**: [CyberX Arena Repository]
- **Documentation**: [Wiki Documentation](./README.md)

---

*Cập nhật lần cuối: $(date)*
