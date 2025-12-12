# API Documentation – HealthPal (Full Implemented Features)

### 4. بنية URIs
API Endpoints Structure:
/api/v1/auth/login
/api/v1/auth/register
/api/v1/consultations
/api/v1/sponsorships
/api/v1/content
/api/v1/weather 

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
2.10 View Available Medical Equipment (wheelchairs, oxygen, etc.)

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
3.13 View Active Public Health Alerts (heatwaves, epidemics, pollution, etc.)

## Group 4: External APIs & Integrations
4.1 Get Current Weather for Any City  
4.2 Get Air Quality Index (PM2.5 & PM10)  
4.3 Get Automatic Health Recommendations Based on Weather & Air Quality  
4.4 Real-time Translation Service (LibreTranslate – Arabic ↔ English)

## Useful Links
- Swagger UI (Live API Docs): http://localhost:8081/swagger-ui.html
- OpenAPI JSON: http://localhost:8081/v3/api-docs
- Postman Collection: `HealthPal API.postman_collection.json` (in repo root)

All endpoints are under `/api/v1/` and fully documented in Swagger.