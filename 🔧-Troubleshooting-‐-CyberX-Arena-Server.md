# 🔧 Troubleshooting - CyberX Arena Server

## 📋 Tổng quan Troubleshooting

Trang này cung cấp hướng dẫn khắc phục các vấn đề thường gặp khi phát triển và vận hành CyberX Arena Server.

## 🚨 Common Issues

### 1. Database Connection Issues

#### Problem: Cannot connect to database
**Symptoms:**
- Application fails to start
- Error: `java.sql.SQLException: Access denied for user`
- Error: `java.net.ConnectException: Connection refused`

**Solutions:**

1. **Check Database Service**
   ```bash
   # Check MySQL service status
   sudo systemctl status mysql
   
   # Start MySQL service
   sudo systemctl start mysql
   ```

2. **Verify Connection Parameters**
   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/internet_cafe
       username: dev_user
       password: dev_password
   ```

3. **Test Database Connection**
   ```bash
   # Test connection manually
   mysql -h localhost -P 3306 -u dev_user -p internet_cafe
   ```

4. **Check Firewall Settings**
   ```bash
   # Check if port 3306 is open
   sudo ufw status
   sudo ufw allow 3306
   ```

#### Problem: Railway Database Connection Issues
**Symptoms:**
- Production app cannot connect to Railway MySQL
- Error: `Connection timeout`

**Solutions:**

1. **Verify Railway Connection String**
   ```
   mysql://root:KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB@switchyard.proxy.rlwy.net:24392/railway
   ```

2. **Check Environment Variables**
   ```bash
   # In Vercel dashboard
   DATABASE_URL=mysql://root:KQwNUDfYBmUqcOEYgIuZBzhBOdepwaFB@switchyard.proxy.rlwy.net:24392/railway
   ```

3. **Test Railway Connection**
   ```bash
   mysql -h switchyard.proxy.rlwy.net -P 24392 -u root -p railway
   ```

### 2. Authentication Issues

#### Problem: JWT Token Invalid
**Symptoms:**
- Error: `401 Unauthorized`
- Error: `JWT signature does not match`

**Solutions:**

1. **Check JWT Secret Configuration**
   ```yaml
   spring:
     security:
       jwt:
         secret: ${JWT_SECRET:mySecretKey}
   ```

2. **Verify Token Format**
   ```bash
   # Token should be in format: Bearer <token>
   Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
   ```

3. **Check Token Expiration**
   ```java
   // Verify token expiration time
   @Value("${spring.security.jwt.expiration}")
   private long jwtExpiration; // Should be 86400000 (24 hours)
   ```

#### Problem: Login Always Fails
**Symptoms:**
- Login endpoint returns 401 even with correct credentials
- Error: `Bad credentials`

**Solutions:**

1. **Check Password Hashing**
   ```java
   @Service
   public class UserService {
       public boolean validatePassword(String rawPassword, String encodedPassword) {
           return passwordEncoder.matches(rawPassword, encodedPassword);
       }
   }
   ```

2. **Verify User Data**
   ```sql
   -- Check if user exists
   SELECT * FROM account WHERE username = 'your_username';
   
   -- Check password hash
   SELECT password FROM account WHERE username = 'your_username';
   ```

3. **Test Password Encoding**
   ```java
   @Test
   void testPasswordEncoding() {
       String rawPassword = "password123";
       String encodedPassword = passwordEncoder.encode(rawPassword);
       assertTrue(passwordEncoder.matches(rawPassword, encodedPassword));
   }
   ```

### 3. Build and Deployment Issues

#### Problem: Maven Build Fails
**Symptoms:**
- Error: `Failed to execute goal`
- Error: `Could not resolve dependencies`

**Solutions:**

1. **Clean and Rebuild**
   ```bash
   mvn clean
   mvn dependency:purge-local-repository
   mvn compile
   ```

2. **Check Java Version**
   ```bash
   java -version  # Should be Java 17+
   mvn -version   # Should show Java 17
   ```

3. **Update Maven Dependencies**
   ```bash
   mvn dependency:resolve
   mvn dependency:tree
   ```

#### Problem: Vercel Deployment Fails
**Symptoms:**
- Build fails on Vercel
- Error: `Build command failed`

**Solutions:**

1. **Check Build Configuration**
   ```json
   {
     "buildCommand": "mvn clean package -DskipTests",
     "outputDirectory": "target",
     "installCommand": "mvn dependency:resolve"
   }
   ```

2. **Verify Environment Variables**
   ```bash
   # Check in Vercel dashboard
   DATABASE_URL
   JWT_SECRET
   SPRING_PROFILES_ACTIVE=prod
   ```

3. **Check Logs**
   ```bash
   vercel logs --follow
   ```

### 4. Application Runtime Issues

#### Problem: Application Won't Start
**Symptoms:**
- Spring Boot application fails to start
- Error: `Application run failed`

**Solutions:**

1. **Check Configuration Files**
   ```bash
   # Verify application.yml syntax
   mvn spring-boot:run -Dspring-boot.run.arguments="--debug"
   ```

2. **Check Port Availability**
   ```bash
   # Check if port 8080 is available
   netstat -tulpn | grep :8080
   
   # Kill process using port 8080
   sudo kill -9 $(lsof -t -i:8080)
   ```

3. **Check Database Schema**
   ```sql
   -- Verify tables exist
   SHOW TABLES;
   
   -- Check table structure
   DESCRIBE computer;
   ```

#### Problem: Slow Performance
**Symptoms:**
- API responses are slow
- Database queries take long time

**Solutions:**

1. **Database Query Optimization**
   ```sql
   -- Add indexes
   CREATE INDEX idx_computer_status ON computer(status);
   CREATE INDEX idx_session_customer ON session(customer_id);
   
   -- Check slow queries
   SHOW PROCESSLIST;
   ```

2. **Connection Pool Configuration**
   ```yaml
   spring:
     datasource:
       hikari:
         maximum-pool-size: 20
         minimum-idle: 5
         connection-timeout: 30000
   ```

3. **Enable Query Logging**
   ```yaml
   spring:
     jpa:
       show-sql: true
       properties:
         hibernate:
           format_sql: true
   ```

### 5. API Issues

#### Problem: CORS Errors
**Symptoms:**
- Error: `Access to fetch at '...' from origin '...' has been blocked by CORS policy`
- Frontend cannot call API

**Solutions:**

1. **Configure CORS**
   ```java
   @Configuration
   public class CorsConfig {
       @Bean
       public CorsConfigurationSource corsConfigurationSource() {
           CorsConfiguration configuration = new CorsConfiguration();
           configuration.setAllowedOriginPatterns(Arrays.asList("*"));
           configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE"));
           configuration.setAllowedHeaders(Arrays.asList("*"));
           configuration.setAllowCredentials(true);
           
           UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
           source.registerCorsConfiguration("/**", configuration);
           return source;
       }
   }
   ```

2. **Test CORS Configuration**
   ```bash
   curl -H "Origin: http://localhost:3000" \
        -H "Access-Control-Request-Method: POST" \
        -H "Access-Control-Request-Headers: X-Requested-With" \
        -X OPTIONS \
        https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/computers
   ```

#### Problem: Validation Errors
**Symptoms:**
- Error: `400 Bad Request`
- Error: `Validation failed`

**Solutions:**

1. **Check Request Format**
   ```json
   {
     "computerName": "PC-001",
     "specifications": "Intel i7, 16GB RAM",
     "ipAddress": "192.168.1.100",
     "pricePerHour": 15000.00,
     "status": "Available"
   }
   ```

2. **Verify Validation Annotations**
   ```java
   public class ComputerDTO {
       @NotBlank(message = "Computer name is required")
       private String computerName;
       
       @NotNull(message = "Price per hour is required")
       @DecimalMin(value = "0.0", message = "Price must be positive")
       private BigDecimal pricePerHour;
   }
   ```

## 🔍 Debugging Techniques

### 1. Log Analysis

#### Enable Debug Logging
```yaml
logging:
  level:
    com.internetcafe.management: DEBUG
    org.springframework.security: DEBUG
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

#### Log Patterns
```java
@Slf4j
@Service
public class ComputerService {
    public ComputerDTO createComputer(ComputerDTO dto) {
        log.info("Creating computer: {}", dto.getComputerName());
        
        try {
            Computer computer = mapper.toEntity(dto);
            Computer saved = repository.save(computer);
            log.info("Computer created successfully with ID: {}", saved.getComputerId());
            return mapper.toDTO(saved);
        } catch (Exception e) {
            log.error("Failed to create computer: {}", e.getMessage(), e);
            throw new ComputerCreationException("Failed to create computer", e);
        }
    }
}
```

### 2. Database Debugging

#### Enable SQL Logging
```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        use_sql_comments: true
```

#### Check Database State
```sql
-- Check active sessions
SELECT * FROM session WHERE end_time IS NULL;

-- Check computer status
SELECT computer_id, computer_name, status FROM computer;

-- Check recent sales
SELECT * FROM sale ORDER BY sale_date DESC LIMIT 10;
```

### 3. API Testing

#### Postman Testing
```bash
# Test login endpoint
POST https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "password"
}
```

#### cURL Testing
```bash
# Test computer endpoint
curl -X GET \
  -H "Authorization: Bearer <jwt_token>" \
  https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/computers
```

## 📊 Monitoring and Health Checks

### 1. Application Health
```bash
# Check application health
curl https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/actuator/health

# Check application info
curl https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/actuator/info
```

### 2. Database Health
```sql
-- Check database status
SHOW STATUS;

-- Check connection count
SHOW STATUS LIKE 'Threads_connected';

-- Check slow queries
SHOW STATUS LIKE 'Slow_queries';
```

### 3. Performance Monitoring
```bash
# Check application metrics
curl https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/actuator/metrics

# Check specific metric
curl https://cyberxarena-server-ov1ynix91-phamthangph13s-projects.vercel.app/api/v1/actuator/metrics/jvm.memory.used
```

## 🆘 Getting Help

### 1. Check Logs
```bash
# Vercel logs
vercel logs --follow

# Local logs
tail -f logs/application.log
```

### 2. Common Resources
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Vercel Documentation](https://vercel.com/docs)
- [Railway Documentation](https://docs.railway.app/)

### 3. Contact Support
- **Developer**: Phạm Thắng
- **Email**: phamthangph13@gmail.com
- **GitHub Issues**: [Create Issue](https://github.com/your-repo/issues)

## 📝 Issue Reporting Template

When reporting issues, please include:

```markdown
## Issue Description
Brief description of the problem

## Environment
- OS: [e.g., Windows 10, Ubuntu 20.04]
- Java Version: [e.g., Java 17]
- Maven Version: [e.g., Maven 3.8.1]
- Database: [e.g., MySQL 8.0]

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Error Logs
```
Paste error logs here
```

## Additional Context
Any other relevant information
```

---

*Cập nhật lần cuối: $(date)*
