# 💻 Development Guide - CyberX Arena Server

## 📋 Tổng quan Development

Hướng dẫn này sẽ giúp bạn setup môi trường phát triển và tham gia vào quá trình phát triển CyberX Arena Server.

## 🛠️ Prerequisites

### Required Software
- **Java 17+**: JDK hoặc OpenJDK
- **Maven 3.8+**: Build tool
- **MySQL 8.0+**: Database
- **Git**: Version control
- **IDE**: IntelliJ IDEA, Eclipse, hoặc VS Code

### Optional Tools
- **Postman**: API testing
- **MySQL Workbench**: Database management
- **Docker**: Containerization (optional)

## 🚀 Setup Development Environment

### 1. Clone Repository
```bash
# Clone repository
git clone https://github.com/your-username/cyberx-arena-server.git
cd cyberx-arena-server

# Checkout development branch
git checkout develop
```

### 2. Database Setup

#### Local MySQL Setup
```bash
# Install MySQL (Ubuntu/Debian)
sudo apt update
sudo apt install mysql-server

# Start MySQL service
sudo systemctl start mysql
sudo systemctl enable mysql

# Create database
mysql -u root -p
```

```sql
-- Create database
CREATE DATABASE internet_cafe;
CREATE USER 'dev_user'@'localhost' IDENTIFIED BY 'dev_password';
GRANT ALL PRIVILEGES ON internet_cafe.* TO 'dev_user'@'localhost';
FLUSH PRIVILEGES;
```

#### Import Schema
```bash
# Import database schema
mysql -u dev_user -p internet_cafe < database.sql

# Import sample data
mysql -u dev_user -p internet_cafe < insert_sample_data.sql
```

### 3. Application Configuration

#### Development Configuration (application-dev.yml)
```yaml
server:
  port: 8080
  servlet:
    context-path: /api/v1

spring:
  profiles:
    active: dev
  
  datasource:
    url: jdbc:mysql://localhost:3306/internet_cafe
    username: dev_user
    password: dev_password
    driver-class-name: com.mysql.cj.jdbc.Driver
    
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
        
  security:
    jwt:
      secret: dev-secret-key
      expiration: 86400000

logging:
  level:
    root: INFO
    com.internetcafe.management: DEBUG
    org.springframework.security: DEBUG
```

### 4. Build and Run
```bash
# Clean and compile
mvn clean compile

# Run tests
mvn test

# Run application
mvn spring-boot:run

# Run with specific profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

## 🏗️ Project Structure

### Directory Organization
```
cyberx-arena-server/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── internetcafe_management/
│   │   │       ├── Application.java
│   │   │       ├── controller/          # REST Controllers
│   │   │       ├── service/            # Business Logic
│   │   │       ├── repository/         # Data Access
│   │   │       ├── entity/             # JPA Entities
│   │   │       ├── dto/                # Data Transfer Objects
│   │   │       ├── mapper/             # Object Mapping
│   │   │       ├── security/           # Security Config
│   │   │       ├── exception/          # Exception Handling
│   │   │       └── util/               # Utilities
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── db/migration/
│   └── test/
│       ├── java/
│       └── resources/
├── docs/                              # Documentation
├── scripts/                           # Deployment scripts
└── pom.xml
```

## 📝 Coding Standards

### 1. Naming Conventions

#### Classes
```java
// Controllers
@RestController
public class ComputerController { }

// Services
@Service
public class ComputerServiceImpl implements ComputerService { }

// Entities
@Entity
public class Computer { }

// DTOs
public class ComputerDTO { }
```

#### Methods
```java
// CRUD operations
public ComputerDTO createComputer(ComputerDTO computerDTO) { }
public ComputerDTO updateComputer(Integer id, ComputerDTO computerDTO) { }
public void deleteComputer(Integer id) { }
public ComputerDTO getComputerById(Integer id) { }

// Business operations
public ComputerDTO startSession(Integer computerId, Integer customerId) { }
public ComputerDTO endSession(Integer sessionId) { }
```

#### Variables
```java
// Use descriptive names
private final ComputerService computerService;
private Integer computerId;
private String computerName;
private BigDecimal pricePerHour;
```

### 2. Code Organization

#### Controller Layer
```java
@RestController
@RequestMapping("/api/v1/computers")
@Validated
public class ComputerController {
    
    private final ComputerService computerService;
    
    public ComputerController(ComputerService computerService) {
        this.computerService = computerService;
    }
    
    @GetMapping
    public ResponseEntity<Page<ComputerDTO>> getAllComputers(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String status,
            Pageable pageable) {
        
        Page<ComputerDTO> computers = computerService.getAllComputers(name, status, pageable);
        return ResponseEntity.ok(computers);
    }
    
    @PostMapping
    public ResponseEntity<ComputerDTO> createComputer(
            @Valid @RequestBody ComputerDTO computerDTO) {
        
        ComputerDTO createdComputer = computerService.createComputer(computerDTO);
        return new ResponseEntity<>(createdComputer, HttpStatus.CREATED);
    }
}
```

#### Service Layer
```java
@Service
@Transactional
public class ComputerServiceImpl implements ComputerService {
    
    private final ComputerRepository computerRepository;
    private final ComputerMapper computerMapper;
    
    public ComputerServiceImpl(ComputerRepository computerRepository, 
                             ComputerMapper computerMapper) {
        this.computerRepository = computerRepository;
        this.computerMapper = computerMapper;
    }
    
    @Override
    public Page<ComputerDTO> getAllComputers(String name, String status, Pageable pageable) {
        Specification<Computer> spec = ComputerSpecification.buildSpecification(name, status);
        Page<Computer> computers = computerRepository.findAll(spec, pageable);
        return computers.map(computerMapper::toDTO);
    }
    
    @Override
    public ComputerDTO createComputer(ComputerDTO computerDTO) {
        Computer computer = computerMapper.toEntity(computerDTO);
        Computer savedComputer = computerRepository.save(computer);
        return computerMapper.toDTO(savedComputer);
    }
}
```

### 3. Error Handling

#### Custom Exceptions
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}

@ResponseStatus(HttpStatus.BAD_REQUEST)
public class ValidationException extends RuntimeException {
    public ValidationException(String message) {
        super(message);
    }
}
```

#### Global Exception Handler
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            System.currentTimeMillis()
        );
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<String> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(FieldError::getDefaultMessage)
            .collect(Collectors.toList());
            
        ErrorResponse error = new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            "Validation failed",
            System.currentTimeMillis(),
            errors
        );
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
}
```

## 🧪 Testing Guidelines

### 1. Unit Tests

#### Service Layer Tests
```java
@ExtendWith(MockitoExtension.class)
class ComputerServiceImplTest {
    
    @Mock
    private ComputerRepository computerRepository;
    
    @Mock
    private ComputerMapper computerMapper;
    
    @InjectMocks
    private ComputerServiceImpl computerService;
    
    @Test
    void createComputer_ShouldReturnComputerDTO_WhenValidInput() {
        // Given
        ComputerDTO inputDTO = new ComputerDTO();
        inputDTO.setComputerName("PC-001");
        
        Computer entity = new Computer();
        entity.setComputerId(1);
        entity.setComputerName("PC-001");
        
        ComputerDTO expectedDTO = new ComputerDTO();
        expectedDTO.setComputerId(1);
        expectedDTO.setComputerName("PC-001");
        
        when(computerMapper.toEntity(inputDTO)).thenReturn(entity);
        when(computerRepository.save(entity)).thenReturn(entity);
        when(computerMapper.toDTO(entity)).thenReturn(expectedDTO);
        
        // When
        ComputerDTO result = computerService.createComputer(inputDTO);
        
        // Then
        assertThat(result).isNotNull();
        assertThat(result.getComputerId()).isEqualTo(1);
        assertThat(result.getComputerName()).isEqualTo("PC-001");
        
        verify(computerMapper).toEntity(inputDTO);
        verify(computerRepository).save(entity);
        verify(computerMapper).toDTO(entity);
    }
}
```

#### Controller Tests
```java
@WebMvcTest(ComputerController.class)
class ComputerControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private ComputerService computerService;
    
    @Test
    void getAllComputers_ShouldReturnPageOfComputers() throws Exception {
        // Given
        ComputerDTO computerDTO = new ComputerDTO();
        computerDTO.setComputerId(1);
        computerDTO.setComputerName("PC-001");
        
        Page<ComputerDTO> page = new PageImpl<>(List.of(computerDTO));
        when(computerService.getAllComputers(any(), any(), any())).thenReturn(page);
        
        // When & Then
        mockMvc.perform(get("/api/v1/computers"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.content").isArray())
            .andExpect(jsonPath("$.content[0].computerId").value(1))
            .andExpect(jsonPath("$.content[0].computerName").value("PC-001"));
    }
}
```

### 2. Integration Tests

#### Repository Tests
```java
@DataJpaTest
class ComputerRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private ComputerRepository computerRepository;
    
    @Test
    void findByStatus_ShouldReturnComputersWithGivenStatus() {
        // Given
        Computer computer1 = new Computer();
        computer1.setComputerName("PC-001");
        computer1.setStatus(ComputerStatus.AVAILABLE);
        
        Computer computer2 = new Computer();
        computer2.setComputerName("PC-002");
        computer2.setStatus(ComputerStatus.IN_USE);
        
        entityManager.persistAndFlush(computer1);
        entityManager.persistAndFlush(computer2);
        
        // When
        List<Computer> availableComputers = computerRepository.findByStatus(ComputerStatus.AVAILABLE);
        
        // Then
        assertThat(availableComputers).hasSize(1);
        assertThat(availableComputers.get(0).getComputerName()).isEqualTo("PC-001");
    }
}
```

## 🔄 Git Workflow

### Branch Strategy
```
main (production)
├── develop (integration)
│   ├── feature/computer-management
│   ├── feature/session-management
│   └── feature/sales-management
├── hotfix/critical-bug-fix
└── release/v1.2.0
```

### Commit Message Convention
```
type(scope): description

feat(computer): add computer status update functionality
fix(session): resolve session end time calculation bug
docs(api): update API documentation for computer endpoints
test(service): add unit tests for ComputerService
refactor(mapper): simplify ComputerMapper implementation
```

### Pull Request Process
1. **Create Feature Branch**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/your-feature-name
   ```

2. **Develop and Test**
   ```bash
   # Make changes
   git add .
   git commit -m "feat: implement your feature"
   
   # Run tests
   mvn test
   ```

3. **Create Pull Request**
   - Push branch to remote
   - Create PR to develop branch
   - Add description and reviewers
   - Wait for review and approval

4. **Merge and Cleanup**
   ```bash
   # After PR is merged
   git checkout develop
   git pull origin develop
   git branch -d feature/your-feature-name
   ```

## 📊 Code Quality

### Static Analysis Tools
- **SpotBugs**: Bug detection
- **PMD**: Code quality analysis
- **Checkstyle**: Code style checking

### Code Coverage
- Target: 80%+ line coverage
- Use JaCoCo for coverage reports
- Focus on critical business logic

### Performance Testing
- Load testing with JMeter
- Database query optimization
- Memory usage monitoring

## 🐛 Debugging

### Local Debugging
```bash
# Run with debug port
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"

# Connect debugger to localhost:5005
```

### Logging
```java
@Slf4j
@Service
public class ComputerServiceImpl implements ComputerService {
    
    public ComputerDTO createComputer(ComputerDTO computerDTO) {
        log.info("Creating computer with name: {}", computerDTO.getComputerName());
        
        try {
            Computer computer = computerMapper.toEntity(computerDTO);
            Computer savedComputer = computerRepository.save(computer);
            log.info("Successfully created computer with ID: {}", savedComputer.getComputerId());
            return computerMapper.toDTO(savedComputer);
        } catch (Exception e) {
            log.error("Failed to create computer: {}", e.getMessage(), e);
            throw new ComputerCreationException("Failed to create computer", e);
        }
    }
}
```

## 📚 Resources

### Documentation
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA Documentation](https://spring.io/projects/spring-data-jpa)
- [Spring Security Documentation](https://spring.io/projects/spring-security)

### Tools
- [Postman Collection](./api/CyberX_Arena_API.postman_collection.json)
- [Database Schema](./database/schema.sql)
- [API Documentation](./api/README.md)

### Learning Resources
- Spring Boot tutorials
- Clean Architecture principles
- REST API best practices
- JWT authentication

---

*Cập nhật lần cuối: $(date)*
