# 🚀 Deployment & Configuration - CyberX Arena Server

## 📋 Tổng quan Deployment

CyberX Arena Server được deploy trên **Vercel** với database MySQL trên **Railway**. Hệ thống được cấu hình để tự động deploy khi có thay đổi code.

## 🌐 Production Environment

### Server Information
- **Platform**: Vercel
- **URL**: https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/
- **Region**: Global CDN
- **SSL**: Automatic HTTPS
- **Custom Domain**: Có thể cấu hình

### Database Information
- **Platform**: Railway
- **Type**: MySQL 8.0
- **Connection String**: 
  ```
  mysql://root:KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB@switchyard.proxy.rlwy.net:24392/railway
  ```

## ⚙️ Configuration Management

### Environment Variables

#### Production Environment Variables
```bash
# Database Configuration
DATABASE_URL=mysql://root:KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB@switchyard.proxy.rlwy.net:24392/railway
SPRING_DATASOURCE_URL=jdbc:mysql://switchyard.proxy.rlwy.net:24392/railway
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-here
JWT_EXPIRATION=86400000

# Application Configuration
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=8080
SERVER_SERVLET_CONTEXT_PATH=/api/v1

# Logging Configuration
LOGGING_LEVEL_ROOT=INFO
LOGGING_LEVEL_COM_INTERNETCAFE_MANAGEMENT=DEBUG
```

#### Development Environment Variables
```bash
# Database Configuration
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/internet_cafe
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=123456

# JWT Configuration
JWT_SECRET=dev-secret-key
JWT_EXPIRATION=86400000

# Application Configuration
SPRING_PROFILES_ACTIVE=dev
SERVER_PORT=8080
```

### Application Configuration Files

#### application.yml (Main Configuration)
```yaml
server:
  port: 8080
  servlet:
    context-path: /api/v1

spring:
  application:
    name: internet-cafe-management
  
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
  
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:mysql://localhost:3306/internet_cafe}
    username: ${SPRING_DATASOURCE_USERNAME:root}
    password: ${SPRING_DATASOURCE_PASSWORD:123456}
    driver-class-name: com.mysql.cj.jdbc.Driver
    
  jpa:
    hibernate:
      ddl-auto: ${JPA_DDL_AUTO:update}
    show-sql: ${JPA_SHOW_SQL:false}
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
        
  flyway:
    enabled: ${FLYWAY_ENABLED:false}
    locations: classpath:db/migration
    baseline-on-migrate: true
    
  security:
    jwt:
      secret: ${JWT_SECRET:mySecretKey}
      expiration: ${JWT_EXPIRATION:86400000}

logging:
  level:
    root: ${LOGGING_LEVEL_ROOT:INFO}
    com.internetcafe.management: ${LOGGING_LEVEL_APP:DEBUG}
    org.springframework.security: DEBUG
  pattern:
    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
  file:
    name: ${LOG_FILE_PATH:logs/application.log}

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

#### application-prod.yml (Production Configuration)
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
  
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        jdbc:
          batch_size: 20
        order_inserts: true
        order_updates: true

logging:
  level:
    root: WARN
    com.internetcafe.management: INFO
  file:
    name: /var/log/cyberx-arena/application.log
    max-size: 100MB
    max-history: 30
```

## 🚀 Deployment Process

### 1. Vercel Deployment

#### Prerequisites
- Vercel account
- GitHub repository connected
- Environment variables configured

#### Deployment Steps
1. **Connect Repository**
   ```bash
   # Install Vercel CLI
   npm i -g vercel
   
   # Login to Vercel
   vercel login
   
   # Link project
   vercel link
   ```

2. **Configure Build Settings**
   ```json
   {
     "buildCommand": "mvn clean package -DskipTests",
     "outputDirectory": "target",
     "installCommand": "mvn dependency:resolve",
     "framework": null
   }
   ```

3. **Deploy**
   ```bash
   # Deploy to production
   vercel --prod
   
   # Deploy preview
   vercel
   ```

#### Vercel Configuration (vercel.json)
```json
{
  "version": 2,
  "builds": [
    {
      "src": "target/management-server-1.0.0.jar",
      "use": "@vercel/java"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "target/management-server-1.0.0.jar"
    }
  ],
  "env": {
    "SPRING_PROFILES_ACTIVE": "prod",
    "DATABASE_URL": "@database_url",
    "JWT_SECRET": "@jwt_secret"
  }
}
```

### 2. Railway Database Setup

#### Database Creation
1. **Create Railway Project**
   - Login to Railway
   - Create new project
   - Add MySQL service

2. **Configure Database**
   ```sql
   -- Create database
   CREATE DATABASE railway;
   
   -- Import schema
   mysql -h switchyard.proxy.rlwy.net -P 24392 -u root -p railway < database.sql
   
   -- Import sample data
   mysql -h switchyard.proxy.rlwy.net -P 24392 -u root -p railway < insert_sample_data.sql
   ```

#### Connection Configuration
```yaml
spring:
  datasource:
    url: jdbc:mysql://switchyard.proxy.rlwy.net:24392/railway?useSSL=true&serverTimezone=UTC
    username: root
    password: KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000
```

## 🔧 Build Configuration

### Maven Configuration (pom.xml)
```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
      <configuration>
        <excludes>
          <exclude>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
          </exclude>
        </excludes>
      </configuration>
    </plugin>
    
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <version>3.11.0</version>
      <configuration>
        <source>17</source>
        <target>17</target>
      </configuration>
    </plugin>
  </plugins>
</build>
```

### Build Commands
```bash
# Development build
mvn clean compile

# Production build
mvn clean package -DskipTests

# Run application
mvn spring-boot:run

# Run with profile
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```

## 🔒 Security Configuration

### JWT Configuration
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Value("${spring.security.jwt.secret}")
    private String jwtSecret;
    
    @Value("${spring.security.jwt.expiration}")
    private long jwtExpiration;
    
    @Bean
    public JwtTokenProvider jwtTokenProvider() {
        return new JwtTokenProvider(jwtSecret, jwtExpiration);
    }
}
```

### CORS Configuration
```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOriginPatterns(Arrays.asList("*"));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}
```

## 📊 Monitoring & Health Checks

### Health Check Endpoints
```
GET /api/v1/actuator/health
GET /api/v1/actuator/info
GET /api/v1/actuator/metrics
```

### Health Check Response
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "MySQL",
        "validationQuery": "isValid()"
      }
    },
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 100000000000,
        "free": 50000000000,
        "threshold": 10485760
      }
    }
  }
}
```

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow
```yaml
name: Deploy to Vercel

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    - name: Cache Maven dependencies
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
    - name: Run tests
      run: mvn test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - uses: actions/checkout@v3
    - name: Deploy to Vercel
      uses: amondnet/vercel-action@v20
      with:
        vercel-token: ${{ secrets.VERCEL_TOKEN }}
        vercel-org-id: ${{ secrets.ORG_ID }}
        vercel-project-id: ${{ secrets.PROJECT_ID }}
        vercel-args: '--prod'
```

## 🐛 Troubleshooting

### Common Deployment Issues

#### 1. Database Connection Issues
```bash
# Check database connectivity
mysql -h switchyard.proxy.rlwy.net -P 24392 -u root -p

# Test connection string
mysql://root:KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB@switchyard.proxy.rlwy.net:24392/railway
```

#### 2. Build Failures
```bash
# Clean and rebuild
mvn clean package -DskipTests

# Check Java version
java -version

# Check Maven version
mvn -version
```

#### 3. Environment Variable Issues
```bash
# Check environment variables in Vercel
vercel env ls

# Add environment variable
vercel env add JWT_SECRET
```

### Log Analysis
```bash
# View application logs
vercel logs

# View specific function logs
vercel logs --follow

# Download logs
vercel logs --download
```

## 📈 Performance Optimization

### Database Optimization
- Connection pooling configuration
- Query optimization
- Index optimization
- Caching strategy

### Application Optimization
- JVM tuning
- Memory optimization
- Response compression
- Static resource caching

### Monitoring Setup
- Application metrics
- Database metrics
- Error tracking
- Performance monitoring

---

*Cập nhật lần cuối: $(date)*
