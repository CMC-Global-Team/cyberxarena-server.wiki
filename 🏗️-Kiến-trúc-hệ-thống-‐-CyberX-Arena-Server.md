# 🏗️ Kiến trúc hệ thống - CyberX Arena Server

## 📋 Tổng quan kiến trúc

CyberX Arena Server được xây dựng theo **Clean Architecture** principles, đảm bảo tính maintainable, testable và scalable. Hệ thống được tổ chức thành các layer rõ ràng với trách nhiệm cụ thể.

## 🎯 Nguyên tắc thiết kế

### 1. **Separation of Concerns**
Mỗi layer có trách nhiệm riêng biệt và không phụ thuộc vào implementation details của layer khác.

### 2. **Dependency Inversion**
Các layer bên trong không phụ thuộc vào layer bên ngoài. Dependencies được inject thông qua interfaces.

### 3. **Single Responsibility**
Mỗi class và method có một trách nhiệm duy nhất và rõ ràng.

### 4. **Open/Closed Principle**
Hệ thống mở cho extension nhưng đóng cho modification.

## 🏛️ Cấu trúc layer

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │   Controllers   │  │   DTOs          │  │  Validation  │ │
│  │   REST APIs     │  │   Request/      │  │  Annotations │ │
│  │   Endpoints     │  │   Response      │  │              │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     BUSINESS LAYER                          │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │    Services     │  │   Mappers       │  │  Specifications│ │
│  │   Business      │  │   DTO ↔ Entity  │  │  Query        │ │
│  │   Logic         │  │   Conversion    │  │  Building     │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   DATA ACCESS LAYER                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │  Repositories   │  │   Entities      │  │  Database    │ │
│  │   Data Access   │  │   JPA Models    │  │  Migrations  │ │
│  │   Interfaces    │  │   Relationships │  │  Flyway      │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE LAYER                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │   Database      │  │   Security      │  │   Utilities   │ │
│  │   MySQL         │  │   JWT + Spring  │  │   Helpers     │ │
│  │   Connection    │  │   Security      │  │   Common      │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Cấu trúc package

```
src/main/java/internetcafe_management/
├── Application.java                 # Main Spring Boot class
├── controller/                      # Presentation Layer
│   ├── ComputerController.java      # Computer management endpoints
│   ├── SessionController.java       # Session management endpoints
│   ├── CustomerController.java      # Customer management endpoints
│   └── SaleController.java          # Sales management endpoints
├── service/                         # Business Layer
│   ├── computer/
│   │   ├── ComputerService.java     # Computer business logic interface
│   │   └── impl/
│   │       └── ComputerServiceImpl.java # Computer service implementation
│   ├── session/
│   │   ├── SessionService.java      # Session business logic interface
│   │   └── impl/
│   │       └── SessionServiceImpl.java # Session service implementation
│   └── impl/                        # Service implementations
├── repository/                      # Data Access Layer
│   ├── computer/
│   │   └── ComputerRepository.java  # Computer data access
│   └── session/
│       └── SessionRepository.java   # Session data access
├── entity/                          # Domain Models
│   ├── Computer.java               # Computer entity
│   ├── Customer.java               # Customer entity
│   ├── Session.java                # Session entity
│   ├── Sale.java                   # Sale entity
│   └── Product.java                # Product entity
├── dto/                            # Data Transfer Objects
│   ├── ComputerDTO.java            # Computer data transfer
│   ├── CustomerDTO.java             # Customer data transfer
│   ├── SessionDTO.java             # Session data transfer
│   └── SaleDTO.java                # Sale data transfer
├── mapper/                         # Object Mapping
│   ├── computer/
│   │   └── ComputerMapper.java      # Computer mapping interface
│   └── session/
│       └── SessionMapper.java       # Session mapping interface
├── security/                       # Security Configuration
│   ├── JwtAuthenticationFilter.java
│   ├── JwtTokenProvider.java
│   └── SecurityConfig.java
├── exception/                      # Exception Handling
│   ├── GlobalExceptionHandler.java
│   ├── ResourceNotFoundException.java
│   └── ValidationException.java
├── specification/                  # Query Specifications
│   └── ComputerSpecification.java # Dynamic query building
└── util/                          # Utilities
    ├── DateUtils.java
    ├── ValidationUtils.java
    └── Constants.java
```

## 🔄 Data Flow

### 1. **Request Processing Flow**
```
Client Request → Controller → Service → Repository → Database
                ↓
Client Response ← DTO ← Mapper ← Entity ← Database Result
```

### 2. **Authentication Flow**
```
Login Request → Authentication Controller → JWT Service → Token Generation
                ↓
Response ← JWT Token ← User Validation ← Database Query
```

### 3. **Session Management Flow**
```
Start Session → Session Controller → Session Service → Computer Status Update
                ↓
Response ← Session Info ← Database Update ← Computer Repository
```

## 🛡️ Security Architecture

### JWT Authentication
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client        │    │   Server        │    │   Database      │
│                 │    │                 │    │                 │
│ 1. Login        │───▶│ 2. Validate     │───▶│ 3. Check User   │
│    Credentials  │    │    Credentials  │    │    Credentials  │
│                 │    │                 │    │                 │
│ 4. Store Token  │◀───│ 5. Generate     │◀───│ 6. Return User  │
│                 │    │    JWT Token    │    │    Info         │
│                 │    │                 │    │                 │
│ 7. API Request  │───▶│ 8. Validate     │    │                 │
│    + Token      │    │    Token        │    │                 │
│                 │    │                 │    │                 │
│ 9. Response     │◀───│ 10. Process     │───▶│ 11. Execute     │
│                 │    │    Request      │    │    Query        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Authorization Levels
- **PUBLIC**: Không cần authentication (login, register)
- **USER**: Cần authentication (view profile, start session)
- **ADMIN**: Cần admin role (manage computers, view reports)

## 🗄️ Database Architecture

### Entity Relationships
```
Customer (1) ──── (N) Session (N) ──── (1) Computer
    │                                      │
    │                                      │
    └─── (1) Account                       └─── (N) Session_Price
    │
    └─── (1) Sale (1) ──── (N) Sale_Detail (N) ──── (1) Product
```

### Key Design Patterns
- **Repository Pattern**: Abstract data access
- **Specification Pattern**: Dynamic query building
- **DTO Pattern**: Data transfer between layers
- **Mapper Pattern**: Object transformation

## ⚡ Performance Considerations

### 1. **Database Optimization**
- Indexes on frequently queried columns
- Connection pooling
- Query optimization

### 2. **Caching Strategy**
- Session data caching
- Computer status caching
- User authentication caching

### 3. **API Optimization**
- Pagination for large datasets
- Lazy loading for relationships
- Response compression

## 🔧 Configuration Management

### Environment-based Configuration
```yaml
# application.yml
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
  datasource:
    url: ${DATABASE_URL:jdbc:mysql://localhost:3306/internet_cafe}
    username: ${DATABASE_USERNAME:root}
    password: ${DATABASE_PASSWORD:123456}
```

### Security Configuration
```yaml
spring:
  security:
    jwt:
      secret: ${JWT_SECRET:mySecretKey}
      expiration: ${JWT_EXPIRATION:86400000}
```

## 📊 Monitoring & Logging

### Application Monitoring
- **Health Checks**: Database connectivity, service status
- **Metrics**: Request count, response time, error rate
- **Logging**: Structured logging with correlation IDs

### Log Levels
- **ERROR**: System errors, exceptions
- **WARN**: Potential issues, deprecated usage
- **INFO**: Business events, user actions
- **DEBUG**: Detailed debugging information

## 🚀 Scalability Considerations

### Horizontal Scaling
- Stateless application design
- Database connection pooling
- Load balancer ready

### Vertical Scaling
- Memory optimization
- CPU optimization
- Database query optimization

---

*Cập nhật lần cuối: $(date)*
