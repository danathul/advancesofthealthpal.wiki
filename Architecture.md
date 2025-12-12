System Architecture
HealthPal follows a clean Layered Architecture built on Spring Boot, promoting maintainability and future scalability.

Layered Architecture Overview:

Presentation Layer (Controllers)
↓
Business Logic Layer (Services)
↓
Data Access Layer (Repositories → Entities)
↓
Database (MySQL)
text- Controllers: Handle HTTP requests, perform authentication/authorization (Spring Security + JWT), and delegate to Services.
- Services: Contain core business logic and transaction management.
- Repositories: Spring Data JPA interfaces for database operations.
- Entities: Java classes representing database tables with relationships.

 Justification for Choosing Spring Boot?

- Rapid development with auto-configuration
- Built-in support for REST APIs, Security, JPA, and Swagger
- Strong production features (Actuator, Monitoring)
- Easy integration with WebSocket and external APIs
- Ideal for both academic and real-world production projects

### Challenges & Solutions
- Real-time communication: Solved with WebSockets.
- Scalability: Prepared for Docker deployment.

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
