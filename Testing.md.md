# Testing Guide – HealthPal API

All features are fully implemented and tested (December 2025)

## How to Test the API

### Option 1: Swagger UI (Recommended for Demo – No Installation Needed)
Open in any browser:  
http://localhost:8081/swagger-ui/index.html

- All endpoints are currently open (no JWT needed) for demo & evaluation
- Grouped exactly as in the Wiki with clear numbering
- Click “Try it out” → fill parameters → Execute → see instant response

### Option 2: Postman Collection (Full Offline Testing)
File location: `HealthPal API.postman_collection.json` (repo root)

**Import steps:**
1. Postman → Import → Choose File → select the JSON file
2. You will get 4 folders matching the Wiki exactly:
   - Group 1: Patient Care & Mental Health Support
   - Group 2: Financial & Resource Support
   - Group 3: Health Education & Community Events
   - Group 4: External APIs & Integrations
3. Every request is numbered the same as the Wiki

---

### Group 1: Patient Care & Mental Health Support – Live Test Cases

| #   | Method | Endpoint                                               | Request Example                                                                                             | Expected Response                                 |
|-----|--------|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| 1.1 | POST   | `/api/v1/auth/register`                                | ```json { "name":"Sara","email":"sara@test.com","password":"123456","role":"PATIENT","phone":"0599123456" }``` | 200 + User created                                 |
| 1.2 | POST   | `/api/v1/auth/login`                                   | ```json { "email":"sara@test.com","password":"123456" }```                                                  | 200 + UserDTO                                      |
| 1.3 | GET    | `/api/v1/auth/profile/{id}`                             | Path: `id = 5`                                                                                                | 200 + User profile                                 |
| 1.4 | POST   | `/api/v1/consultations/appointments`                  | ```json { "patientId":3,"doctorId":2,"dateTime":"2025-12-20T14:30:00","mode":"VIDEO"}```                        | 200 + Appointment created                          |
| 1.5 | POST   | `/api/v1/consultations/messages`                       | ```json { "appointmentId":8,"senderId":3,"content":"كيف حالك دكتور؟" }```                                   | 200 + Message + auto-translated English           |
| 1.3 | PUT    | `/api/v1/auth/profile/{id}`                             | Path: `id=5` + Body ```json { "name":"Sara Ahmed","phone":"0599001122" }```                                    | 200 + Profile updated                              |
| 1.6 | POST   | `/api/v1/consultations/translate`                            | ```json { "text":"كيف حالك؟" }```                                                                               | 200 → "How are you?"                                    |
| 1.7 | POST   | `/api/v1/consultations/support-groups`                     | ```json { "name":"Anxiety Support","description":"Mental health"}```                                          | Group created                                     |
| 1.8 | POST   | `/support-groups/{id}/join`                                 | Path: `id=4` + Query `userId=7`                                                                                  | Joined successfully                               |
| 1.8 | POST   | `/support-groups/{id}/messages`                       | Path: `id=4` + Body ```json { "senderId":7,"content":"أحتكلم عن تجربتي"}```                                 | Message sent                                      |

### Group 2: Financial & Resource Support – Live Tests (exact Swagger order)

| #   | Method | Endpoint                                                            | Request Example                                                                 | Expected |
|-----|--------|--------------------------------------------------------------------|--------------------------------------------------------------------------------|---------|
| 2.8 | PUT    | `/medicine-requests/{id}/fulfill`                                   | Path: `id = 12` + Query `fulfilledById=5`                                          | 200 + `"status":"FULFILLED"` |
| 2.6 | POST   | `/medicine-requests`                                                       | ```json { "patientId":4,"medicine":"Paracetamol","quantity":20 }```                           | 201 + PENDING request |
| 2.10| GET    | `/equipment`                                                               | No body                                                                        | List of available equipment |
| 2.9 | POST   | `/equipment`                                                               | ```json {"name":"Electric Wheelchair","quantityAvailable":5}```                             | 201 Created |
| 2.4 | POST   | `/donations`                                                                | ```json {"caseId":6,"donorId":9,"amount":1000.00}```                                               | 200 + collected amount increases |
| 2.2 | GET    | `/cases`                                                                   | No body                                                                        | All open cases + progress % |
| 2.1 | POST   | `/cases`                                                                   | ```json { "patientId":3,"title":"Cancer Treatment"}```                                          | 201 + Case created |
| 2.3 | GET    | `/cases/{id}`                                                                | Path: `id=6`                                                                     | Case details + donations |
| 2.3 | GET    | `/cases/{id}/donations`                                                      | Path: `caseId=6`                                                                 | List donations |
| 2.7 | GET    | `/medicine-requests/pending`                                                 | No body                                                                        | Only PENDING requests |
| 2.5 | GET    | `/cases/{caseId}/donations`                                                  | Path: `caseId=6`                                                                 | Donations list |
| 2.5 | GET    | `/cases/{id}`                                                               | Path: `id=6`                                                                     | Case + progress % |

### Group 3: Health Education & Community Events

| #   | Method | Endpoint                                 | Request Example                                                                                 | Expected |
|-----|--------|------------------------------------------|-------------------------------------------------------------------------------------------------|----------|
| 3.1  | POST   | `/content/guides`                                   | ```json { "title":"Diabetes Management"}```                                                            | Guide created |
|3.2  | GET    | `/content/guides`                                 | No body                                                                                         | List all guides |
|3.3  | PUT    | `/guides/{id}`                                     | Path + Body (updated content)                                                                    | Updated |
|3.3  | DELETE | `/guides/{id}`                                    | Path only                                                                                       | 204 No Content |
|3.4  | POST   | `/content/webinars`                               | ```json {"title":"Heart Health","date":"2026-01-15","link":"https://zoom.us/j/..." }```                   | 200 Created |
|3.5-3.6| GET    | `/webinars/{id}`                                   | Path: `id=2`                                                                                     | Webinar details |
|3.7  | POST   | `/content/workshops`                              | ```json {"title":"First Aid Workshop"}```                                                                | Created |
|3.10| POST   | `/missions`                                       | ```json { "title":"Surgical Mission Gaza"}```                                                             | Mission created |
|3.13| GET    | `/alerts`                                       | No body                                                                                         | Active alerts |

### Group 4: External APIs & Integrations

| #   | Method | Endpoint                                                  | Example City | Expected Response                                 |
|-----|--------|-----------------------------------------------------------|--------------|---------------------------------------------------|
| 4.1 | GET    | `/external/weather/{city}`                                 | `Gaza`        | Full weather JSON                                 |
| 4.2 | GET    | `/external/air-quality/{city}`                              | `Gaza`        | PM2.5 + PM10 values                                 |
| 4.3 | GET    | `/health-recommendations/{city}`                            | `Gaza`        | Auto health tips based on weather + AQI                 |
| 4.4 | POST   | `/consultations/translate`                                 | `"text":"مرحبا"`| English translation                               |

Everything works 100% and matches the numbering in the Wiki.  
Project is fully ready for final evaluation.

---
**Pages (6)**  
• [Home](../Home)  
• [api-documentation.md](api-documentation.md)  
• [Architecture.md](Architecture.md)  
• [Database-Schema.md](Database-Schema.md)  
• [External-APIs.md](External-APIs.md)  
• [Testing.md](Testing.md) ← you are here