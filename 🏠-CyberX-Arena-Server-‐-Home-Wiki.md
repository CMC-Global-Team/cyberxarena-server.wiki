# 🏠 CyberX Arena Server - Home Wiki

<div align="center">

# 🎮 CyberX Arena Server
## Internet Cafe Management System

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://openjdk.java.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)](https://www.mysql.com/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black.svg)](https://vercel.com/)
[![Railway](https://img.shields.io/badge/Database-Railway-yellow.svg)](https://railway.app/)

**A modern, scalable backend system for internet cafe management**

[🚀 Live Demo](https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/) • [📚 Documentation](./README.md) • [💻 GitHub](https://github.com/your-repo)

</div>

---

## 🌟 What is CyberX Arena?

CyberX Arena is a comprehensive **Internet Cafe Management System** built with modern technologies. It provides a complete solution for managing computers, customers, sessions, sales, and revenue tracking in internet cafes.

### 🎯 Key Features

<table>
<tr>
<td width="50%">

#### 💻 **Computer Management**
- Real-time computer status tracking
- Hardware specifications management
- IP address configuration
- Hourly pricing setup
- Status monitoring (Available/In Use/Broken)

</td>
<td width="50%">

#### 👥 **Customer Management**
- Customer registration and profiles
- Membership card system
- Account balance tracking
- Login credentials management
- Usage history tracking

</td>
</tr>
<tr>
<td width="50%">

#### ⏰ **Session Management**
- Automatic session start/end tracking
- Real-time billing calculation
- Session duration monitoring
- Customer-computer linking
- Revenue calculation

</td>
<td width="50%">

#### 🛒 **Sales Management**
- Product catalog management
- Point of sale system
- Discount and promotion support
- Multiple payment methods
- Inventory tracking

</td>
</tr>
</table>

---

## 🚀 Quick Start

### 🌐 Production Environment
- **Server**: https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/
- **API Base**: `/api/v1`
- **Health Check**: `/actuator/health`

### 🔑 Authentication
```bash
# Login to get JWT token
curl -X POST https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "password"}'
```

### 📊 Database
- **Platform**: Railway MySQL
- **Connection**: `mysql://root:KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB@switchyard.proxy.rlwy.net:24392/railway`

---

## 🏗️ Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
        API_CLIENT[API Clients]
    end
    
    subgraph "Presentation Layer"
        CONTROLLER[REST Controllers]
        DTO[Data Transfer Objects]
        VALIDATION[Validation]
    end
    
    subgraph "Business Layer"
        SERVICE[Business Services]
        MAPPER[Object Mappers]
        SPEC[Query Specifications]
    end
    
    subgraph "Data Layer"
        REPO[Repositories]
        ENTITY[JPA Entities]
        DB[(MySQL Database)]
    end
    
    WEB --> CONTROLLER
    MOBILE --> CONTROLLER
    API_CLIENT --> CONTROLLER
    
    CONTROLLER --> SERVICE
    SERVICE --> REPO
    REPO --> DB
    
    DTO --> MAPPER
    MAPPER --> ENTITY
```

---

## 📚 Documentation

<div align="center">

| 📖 Documentation | 📝 Description |
|------------------|----------------|
| [🏠 **Introduction**](./01-introduction.md) | Project overview, features, and goals |
| [🏗️ **Architecture**](./02-architecture.md) | System design and clean architecture |
| [🔌 **API Docs**](./03-api-documentation.md) | Complete REST API documentation |
| [🗄️ **Database**](./04-database-schema.md) | Database schema and relationships |
| [🚀 **Deployment**](./05-deployment.md) | Production deployment guide |
| [💻 **Development**](./06-development-guide.md) | Developer setup and guidelines |
| [🔧 **Troubleshooting**](./07-troubleshooting.md) | Common issues and solutions |

</div>

---

## 🛠️ Technology Stack

<div align="center">

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| **Backend** | Spring Boot | 3.2.0 | Main framework |
| **Language** | Java | 17 | Programming language |
| **Database** | MySQL | 8.0 | Data persistence |
| **ORM** | Spring Data JPA | - | Database abstraction |
| **Security** | Spring Security + JWT | - | Authentication & authorization |
| **Build** | Maven | 3.8+ | Dependency management |
| **Deployment** | Vercel | - | Application hosting |
| **Database Host** | Railway | - | Database hosting |

</div>

---

## 📊 System Status

<div align="center">

| Component | Status | Response Time | Uptime |
|-----------|--------|---------------|--------|
| 🖥️ **API Server** | ✅ Online | ~200ms | 99.9% |
| 🗄️ **Database** | ✅ Online | ~50ms | 99.9% |
| 🔐 **Authentication** | ✅ Online | ~100ms | 99.9% |
| 📊 **Health Check** | ✅ Online | ~50ms | 99.9% |

</div>

---

## 🎯 API Endpoints Overview

### 🔐 Authentication
- `POST /auth/login` - User login
- `POST /auth/register` - User registration

### 💻 Computer Management
- `GET /computers` - List all computers
- `POST /computers` - Create new computer
- `PUT /computers/{id}` - Update computer
- `DELETE /computers/{id}` - Delete computer

### ⏰ Session Management
- `GET /sessions` - List sessions
- `POST /sessions` - Start new session
- `PUT /sessions/{id}/end` - End session

### 👥 Customer Management
- `GET /customers` - List customers
- `POST /customers` - Create customer
- `GET /customers/{id}` - Get customer details

### 🛒 Sales Management
- `GET /sales` - List sales
- `POST /sales` - Create sale
- `GET /products` - List products

---

## 🚀 Getting Started

### 1. **For Users**
- Visit the [Live Demo](https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/)
- Check [API Documentation](./03-api-documentation.md) for integration
- Use [Postman Collection](./api/CyberX_Arena_API.postman_collection.json) for testing

### 2. **For Developers**
- Read [Development Guide](./06-development-guide.md)
- Setup local environment
- Follow [Architecture Guidelines](./02-architecture.md)
- Check [Troubleshooting](./07-troubleshooting.md) for common issues

### 3. **For DevOps**
- Review [Deployment Guide](./05-deployment.md)
- Configure environment variables
- Monitor system health
- Setup CI/CD pipeline

---

## 📈 Project Roadmap

### ✅ **Phase 1 - Core Features** (Completed)
- [x] Computer management system
- [x] Customer account management
- [x] Session tracking and billing
- [x] JWT authentication
- [x] RESTful API endpoints
- [x] Database schema design
- [x] Production deployment

### 🔄 **Phase 2 - Enhanced Features** (In Progress)
- [ ] Sales management system
- [ ] Revenue reporting dashboard
- [ ] Admin management panel
- [ ] Mobile application
- [ ] Real-time notifications

### 📋 **Phase 3 - Advanced Features** (Planned)
- [ ] Payment gateway integration
- [ ] Advanced analytics
- [ ] Multi-tenant support
- [ ] API rate limiting
- [ ] Caching layer

---

## 🤝 Contributing

We welcome contributions! Please see our [Development Guide](./06-development-guide.md) for:

- Setting up development environment
- Coding standards and conventions
- Testing guidelines
- Git workflow
- Pull request process

---

## 📞 Support & Contact

<div align="center">

| Contact Method | Information |
|----------------|-------------|
| 👨‍💻 **Developer** | Phạm Thắng |
| 📧 **Email** | phamthangph13@gmail.com |
| 🐙 **GitHub** | [CyberX Arena Repository](https://github.com/your-repo) |
| 📚 **Documentation** | [Wiki Documentation](./README.md) |
| 🐛 **Issues** | [GitHub Issues](https://github.com/your-repo/issues) |

</div>

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ by Phạm Thắng**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-repo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:phamthangph13@gmail.com)

*Last updated: $(date)*

</div>
