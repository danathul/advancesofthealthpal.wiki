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

### Quick Live Test Flow (Demo Ready)
1. Register → 1.1  
2. Login → 1.2 → copy JWT  
3. Book Appointment → 1.4  
4. Send Message (auto-translated) → 1.5 + 1.6  
5. Create Sponsorship Case → 2.1  
6. Donate → 2.4  
7. Check Weather Gaza → 4.1  
8. Translate any message → 4.4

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