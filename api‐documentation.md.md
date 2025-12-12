# API Documentation – HealthPal (Full Implemented Features)

## Group 1: Patient Care & Mental Health Support
1.1 User Registration  
1.2 User Login  
1.3 View & Update User Profile  
1.4 Book Appointment (Video / Audio / Chat – Physical or Mental)  
1.5 Real-time Messaging during Appointment  
1.6 Instant Message Translation (Arabic ↔ English)  
1.7 Create & Join Support Groups (Community Chat)  
1.8 Post and View Messages in Support Groups  
1.9 Anonymous Therapy Mode  

## Group 2: Financial & Resource Support
2.1 Create Medical Treatment Sponsorship Case  
2.2 View All Open Sponsorship Cases with Progress Percentage  
2.3 View Single Case Details with Donation Progress  
2.4 Donate to a Case (Anonymous Option Available)  
2.5 View All Donations Received for a Case  
2.6 Request Medicine Delivery  
2.7 View Pending Medicine Requests (Admin / Volunteer)  
2.8 Fulfill / Mark Medicine Request as Delivered  
2.9 Add Medical Equipment to Inventory  
2.10 View Available Medical Equipment  

## Group 3: Health Education & Community Events
3.1 Create Health Guide / Article  
3.2 View All Health Guides  
3.3 View, Update & Delete Health Guide (Admin only)  
3.4 Create Webinar  
3.5 View All Webinars (Upcoming & Past)  
3.6 View Webinar Details  
3.7 Create Workshop  
3.8 View All Workshops  
3.9 View Workshop Details  
3.10 Create Medical Mission  
3.11 View All Medical Missions  
3.12 View Medical Mission Details  
3.13 View Active Public Health Alerts  

## Group 4: External APIs & Integrations
4.1 Get Current Weather for Any City  
4.2 Get Air Quality Index (PM2.5 & PM10)  
4.3 Get Automatic Health Recommendations Based on Weather & AQI  
4.4 Real-time Translation Service (LibreTranslate – Arabic ↔ English)

## Useful Links
- Swagger UI (Live API Docs): http://localhost:8081/swagger-ui.html  
- OpenAPI JSON: http://localhost:8081/v3/api-docs  
- Postman Collection: `HealthPal API.postman_collection.json` (in repo root)

## API Endpoints Mapping (Real Endpoints – Dec 2025)

| Feature ID | Method | Endpoint                                    | Description                                  | Auth Required |
|-----------|--------|---------------------------------------------|----------------------------------------------|---------------|
| 1.1       | POST   | `/api/v1/auth/register`                     | User Registration                            | No            |
| 1.2       | POST   | `/api/v1/auth/login`                        | User Login                                   | No            |
| 1.3       | GET    | `/api/v1/auth/profile/{id}`                 | View Profile                                 | Yes           |
| 1.3       | PUT    | `/api/v1/auth/profile/{id}`                 | Update Profile                               | Yes           |
| 1.4       | POST   | `/api/v1/consultations/appointments`        | Book Appointment                             | Yes           |
| 1.5–1.6   | POST   | `/api/v1/consultations/messages`            | Send Message + Auto Translation              | Yes           |
| 1.5–1.6   | GET    | `/api/v1/consultations/appointments/{id}/messages` | Get Messages                   | Yes           |
| 1.7–1.8   | POST   | `/api/v1/consultations/support-groups`      | Create Support Group                         | Yes           |
| 1.7–1.8   | POST   | `/api/v1/consultations/support-groups/{id}/join` | Join Group                      | Yes           |
| 1.7–1.8   | POST   | `/api/v1/consultations/support-groups/{id}/messages` | Post Group Message         | Yes           |
| 2.1       | POST   | `/api/v1/sponsorship-resources/cases`       | Create Sponsorship Case                      | Yes           |
| 2.2–2.3   | GET    | `/api/v1/sponsorship-resources/cases`       | List Open Cases + Progress                   | No            |
| 2.3       | GET    | `/api/v1/sponsorship-resources/cases/{id}`  | Case Details + Progress                      | No            |
| 2.4       | POST   | `/api/v1/sponsorship-resources/donations`   | Donate (Anonymous option)                    | Optional      |
| 2.6       | POST   | `/api/v1/sponsorship-resources/medicine-requests` | Request Medicine                | Yes           |
| 2.7–2.8   | GET    | `/api/v1/sponsorship-resources/medicine-requests/pending` | Pending Requests       | Yes           |
| 2.8       | PUT    | `/api/v1/sponsorship-resources/medicine-requests/{id}/fulfill` | Fulfill Request   | Yes           |
| 2.9–2.10  | POST   | `/api/v1/sponsorship-resources/equipment`   | Add Equipment                                | Yes           |
| 2.10      | GET    | `/api/v1/sponsorship-resources/equipment`   | View Available Equipment                     | No            |
| 3.1–3.3   | POST   | `/api/v1/content/guides`                    | Create / Update / Delete Guide               | Yes (Admin)   |
| 3.2       | GET    | `/api/v1/content/guides`                    | List All Guides                              | No            |
| 3.4–3.6   | POST   | `/api/v1/content/webinars`                  | Create Webinar                               | Yes (Admin)   |
| 3.5–3.6   | GET    | `/api/v1/content/webinars`                  | List & Details                               | No            |
| 3.7–3.9   | POST   | `/api/v1/content/workshops`                 | Create Workshop                              | Yes (Admin)   |
| 3.8–3.9   | GET    | `/api/v1/content/workshops`                 | List & Details                               | No            |
| 3.10–3.12 | POST   | `/api/v1/content/missions`                  | Create Mission                               | Yes (Admin)   |
| 3.11–3.12 | GET    | `/api/v1/content/missions`                  | List & Details                               | No            |
| 3.13      | GET    | `/api/v1/alerts`                            | Active Public Health Alerts                  | No            |
| 4.1–4.3   | GET    | `/api/v1/external/weather/{city}`           | Weather + AQI + Recommendations             | No            |
| 4.4       | POST   | `/api/v1/consultations/translate`           | Real-time Translation                        | Yes           |

---

**Pages (6)**  
• [Home](../README.md)  
• [api-documentation.md](api-documentation.md) ← you are here  
• [Architecture.md](Architecture.md)  
• [Database-Schema.md](Database-Schema.md)  
• [External-APIs.md](External-APIs.md)  
• [Testing.md](Testing.md)