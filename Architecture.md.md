# System Architecture 

## Architecture Overview

Swagger UI for testing and exploring APIs:  
[http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)

HealthPal follows a **layered architecture** pattern with clear separation of concerns:
```
┌─────────────────────────────────────┐
│     Presentation Layer              │
│  (REST Controllers + Swagger UI)    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Service Layer (Business Logic) │
│  - AuthService                      │
│  - ConsultationService              │
│  - SponsorshipService               │
│  - ContentService                   │
│  - WeatherService                   │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Repository Layer (Data Access)    │
│  - JPA Repositories                 │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         Database Layer              │
│         MySQL 8.0                   │
└─────────────────────────────────────┘
```

---

## Technology Justification

###  Why Spring Boot?

#### 1. **Scalability**
- Built-in support for microservices architecture
- Easy horizontal scaling with load balancing
- Connection pooling for database optimization
- Async processing capabilities

#### 2. **Security**
- Spring Security provides robust authentication/authorization
- Protection against common vulnerabilities (CSRF, XSS, SQL Injection)
- HTTPS support out of the box
- Critical for healthcare data protection (HIPAA-like requirements)

#### 3. **Maintainability**
- Clear separation of concerns (Controller → Service → Repository)
- Dependency injection makes testing easier
- Convention over configuration reduces boilerplate
- Large community = easier troubleshooting

#### 4. **Development Efficiency**
- Auto-configuration speeds up development
- Embedded Tomcat server (no separate server needed)
- Hot reload with Spring DevTools
- Rich ecosystem of libraries and integrations

#### 5. **Enterprise-Ready**
- Production-ready features (actuator, metrics, health checks)
- Transaction management built-in
- Exception handling framework
- Logging and monitoring support

---

###  Why MySQL?

1. **Reliability**: ACID compliance ensures data integrity (critical for medical records)
2. **Performance**: Optimized for read-heavy operations (patient records, consultations)
3. **Relationships**: Strong support for foreign keys and complex joins
4. **Compatibility**: Works seamlessly with Spring Data JPA
5. **Community**: Extensive documentation and support

---

###  Why Swagger/OpenAPI?

1. **Interactive Documentation**: Developers can test APIs directly
2. **Automatic Generation**: Annotations automatically generate docs
3. **Client SDK Generation**: Can generate client code in multiple languages
4. **Standardization**: Industry-standard API specification format

-------------

 Design Patterns Used

### 1. *Repository Pattern*
_java
public interface UserRepository extends JpaRepository<User, Integer> {
    Optional<User> findByEmail(String email);
}

**Benefits**: Abstracts data access logic, easy to mock for testing

### 2. *DTO Pattern*
_java
 //Separate DTOs from Entities to avoid exposing internal structure
public class UserDTO {
    private Integer id;
    private String name;
    private String email;
    // No password field exposed!
}
_
**Benefits**: Security (hide sensitive fields), versioning, validation

### 3. *Service Layer Pattern*
_java
@Service
public class AuthServiceImpl implements AuthService {
    // Business logic centralized here
}
_
**Benefits**: Reusability, testability, transaction management

### 4. *Dependency Injection*
_java
@RequiredArgsConstructor // Lombok generates constructor
public class AuthController {
    private final AuthService authService; // Injected
}
_
**Benefits**: Loose coupling, easier testing, flexibility

--------

## API Design Principles

### RESTful Conventions
- **GET**: Retrieve resources (`/api/v1/users/{id}`)
- **POST**: Create resources (`/api/v1/auth/register`)
- **PUT**: Update resources (`/api/v1/profile/{id}`)
- **DELETE**: Remove resources (`/api/v1/guides/{id}`)

### Versioning Strategy
- URI versioning: `/api/v1/...`
- Allows breaking changes in future versions without affecting existing clients

### Error Handling
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
throw new ResponseStatusException(HttpStatus.NOT_FOUND, "User not found");
```
- Standard HTTP status codes
- Meaningful error messages
- Consistent error response format

---------

## Security Measures

1. **Spring Security Configuration**
   - JWT token-based authentication (ready for implementation)
   - Role-based access control (PATIENT, DOCTOR, COUNSELOR)
   - CSRF protection disabled for API (stateless design)

2. **Data Validation**
   - `@Valid` annotations on DTOs
   - Bean validation constraints
   - Input sanitization

3. **SQL Injection Prevention**
   - JPA parameterized queries
   - No raw SQL string concatenation

---------

## Performance Optimizations

1. **Connection Pooling**: HikariCP (Spring Boot default)
2. **Lazy Loading**: JPA relationships loaded only when needed
3. **Caching Strategy**: Ready for Redis integration
4. **Async Processing**: External API calls don't block main thread

---------

## Deployment Architecture (Production-Ready)
```
Internet
    │
    ▼
┌─────────────┐
│  NGINX      │ (Reverse Proxy + Load Balancer)
│  (SSL/TLS)  │
└──────┬──────┘
       │
   ┌───┴───┐
   ▼       ▼
[Spring]  [Spring]  (Multiple instances)
   │       │
   └───┬───┘
       ▼
   [MySQL Master]
       │
       ▼
   [MySQL Replica] (Read scaling)
```

------

## Future Enhancements

1. **Microservices Migration**: Split into smaller services (Auth, Consultation, Payment)
2. **Message Queue**: RabbitMQ for async notifications
3. **Caching Layer**: Redis for session management
4. **CDN Integration**: CloudFlare for static content
5. **Container Orchestration**: Docker + Kubernetes