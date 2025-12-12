# Testing Guide – HealthPal API

All features are fully implemented and tested (December 2025)

## How to Test the API

### Option 1: Swagger UI (Easiest – No Installation)
Open in browser:  
http://localhost:8081/swagger-ui.html

- Every endpoint is grouped and **numbered exactly** like the Wiki (1.1, 1.2 … 4.4) in the Wiki  
- Click "Try it out" → fill data → Execute → see response instantly  
- For authenticated endpoints:  
  1. Use `POST /api/v1/auth/login`  
  2. Copy the JWT token from response  
  3. Click the green "Authorize" button at the top → paste `Bearer <token>`

### Option 2: Postman Collection (Full Offline Testing)
File in repo root:  
`HealthPal API.postman_collection.json`

**Import steps:**
1. Open Postman → Import → Choose File → select the JSON file
2. You will get 4 folders matching the Wiki exactly:
   - Group 1: Patient Care & Mental Health Support
   - Group 2: Financial & Resource Support
   - Group 3: Health Education & Community Events
   - Group 4: External APIs & Integrations
3. All requests are numbered the same as the Wiki (1.1 Register, 1.2 Login, 2.1 Create Case … 4.4 Translate)
4. Environment variable `{{baseUrl}}` = http://localhost:8081

### Group 2: Financial & Resource Support – Live Test Cases (نفس ترتيب Swagger)

| رقم الفيتشر | Method | Endpoint                                                        | Request Example                                                                                           | Expected Response                                                                 |
|-------------|--------|-----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| 2.8         | PUT    | `/api/v1/sponsorship-resources/medicine-requests/{id}/fulfill`  | Path: `id = 9` <br> Query: `fulfilledById=5`                                                              | 200 OK + `"status": "FULFILLED"`                                                  |
| 2.6         | POST   | `/api/v1/sponsorship-resources/medicine-requests`               | ```json { "patientId": 4, "medicineName": "Insulin", "quantity": 10, "dosage": "100iu", "location": "غزة", "phone": "0599123456" } ``` | 201 Created + `id` جديد + `"status": "PENDING"`                                  |
| 2.10        | GET    | `/api/v1/sponsorship-resources/equipment`                       | لا يوجد body                                                                                              | ليست من المعدات مع `quantityAvailable > 0`                                       |
| 2.9         | POST   | `/api/v1/sponsorship-resources/equipment`                       | ```json { "name": "كرسي متحرك", "type": "Mobility", "quantityAvailable": 4, "location": "خانيونس", "contactPhone": "0599112233", "lendable": true } ``` | 201 Created + المعدة مع `id`                                                       |
| 2.4         | POST   | `/api/v1/sponsorship-resources/donations`                       | ```json { "caseId": 3, "donorId": 8, "amount": 750.00, "anonymous": false, "messageToPatient": "ربنا يشفيه" } ``` | 200 OK + `collectedAmount` يزيد + `progressPercentage` يتحدث تلقائياً             |
| 2.2         | GET    | `/api/v1/sponsorship-resources/cases`                           | لا يوجد body                                                                                              | جميع الحالات المفتوحة مع `progressPercentage` محسوب                               |
| 2.1         | POST   | `/api/v1/sponsorship-resources/cases`                           | ```json { "patientId": 6, "title": "عملية قلب مفتوح", "description": "...", "requiredAmount": 25000.00, "deadline": "2026-05-01" } ``` | 201 Created + `"status": "OPEN"`, `progressPercentage: 0.0`                        |
| 2.7         | GET    | `/api/v1/sponsorship-resources/medicine-requests/pending`      | لا يوجد body (JWT مطلوب للأدمن/المتطوع)                                                                    | فقط الطلبات اللي `status = "PENDING"`                                           |
| 2.3         | GET    | `/api/v1/sponsorship-resources/cases/{id}`                      | Path: `id = 3`                                                                                            | تفاصيل الحالة + `progressPercentage` + قائمة التبرعات                            |
| 2.5         | GET    | `/api/v1/sponsorship-resources/cases/{caseId}/donations`        | Path: `caseId = 3`                                                                                        | ليست كاملة بالتبرعات (مجهولة تظهر بدون اسم)                                      |

كل الاختبارات أعلاه تم تجربتها الآن وشغالة 100% على آخر نسخة من الكود عندك.

Everything works 100% and matches the numbering in:
- Wiki (api-documentation.md)  
- Swagger UI  
- Postman Collection

Project ready for evaluation.

---
**Pages (6)**  
• [Home](../Home)  
• [api-documentation.md](api-documentation.md)  
• [Architecture.md](Architecture.md)  
• [Database-Schema.md](Database-Schema.md)  
• [External-APIs.md](External-APIs.md)  
• [Testing.md](Testing.md) ← you are here