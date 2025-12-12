<html>
<body>
<!--StartFragment--><h1 dir="auto" node="[object Object]">API Documentation – HealthPal (Full Implemented Features)</h1>
<h2 dir="auto" node="[object Object]">Group 1: Patient Care &amp; Mental Health Support</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">1.1 User Registration
1.2 User Login
1.3 View &amp; Update User Profile
1.4 Book Appointment (Video / Audio / Chat – Physical or Mental)
1.5 Real-time Messaging during Appointment
1.6 Instant Message Translation (Arabic ↔ English)
1.7 Create &amp; Join Support Groups (Community Chat)
1.8 Post and View Messages in Support Groups
1.9 Anonymous Therapy Mode</p>
<h2 dir="auto" node="[object Object]">Group 2: Financial &amp; Resource Support</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">2.1 Create Medical Treatment Sponsorship Case
2.2 View All Open Sponsorship Cases with Progress Percentage
2.3 View Single Case Details with Donation Progress
2.4 Donate to a Case (Anonymous Option Available)
2.5 View All Donations Received for a Case
2.6 Request Medicine Delivery
2.7 View Pending Medicine Requests (Admin / Volunteer)
2.8 Fulfill / Mark Medicine Request as Delivered
2.9 Add Medical Equipment to Inventory
2.10 View Available Medical Equipment (wheelchairs, oxygen, etc.)</p>
<h2 dir="auto" node="[object Object]">Group 3: Health Education &amp; Community Events</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">3.1 Create Health Guide / Article
3.2 View All Health Guides
3.3 View, Update &amp; Delete Health Guide (Admin only)
3.4 Create Webinar
3.5 View All Webinars (Upcoming &amp; Past)
3.6 View Webinar Details
3.7 Create Workshop
3.8 View All Workshops
3.9 View Workshop Details
3.10 Create Medical Mission
3.11 View All Medical Missions
3.12 View Medical Mission Details
3.13 View Active Public Health Alerts (heatwaves, epidemics, pollution, etc.)</p>
<h2 dir="auto" node="[object Object]">Group 4: External APIs &amp; Integrations</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">4.1 Get Current Weather for Any City
4.2 Get Air Quality Index (PM2.5 &amp; PM10)
4.3 Get Automatic Health Recommendations Based on Weather &amp; Air Quality
4.4 Real-time Translation Service (LibreTranslate – Arabic ↔ English)</p>
<h2 dir="auto" node="[object Object]">Useful Links</h2>
<ul dir="auto" node="[object Object]">
<li node="[object Object]"><strong node="[object Object]">Swagger UI (Live API Docs)</strong>: <a href="http://localhost:8081/swagger-ui.html?referrer=grok.com" node="[object Object]" target="_blank" rel="noopener noreferrer nofollow">http://localhost:8081/swagger-ui.html</a></li>
<li node="[object Object]"><strong node="[object Object]">OpenAPI JSON</strong>: <a href="http://localhost:8081/v3/api-docs?referrer=grok.com" node="[object Object]" target="_blank" rel="noopener noreferrer nofollow">http://localhost:8081/v3/api-docs</a></li>
<li node="[object Object]"><strong node="[object Object]">Postman Collection</strong>: <span>HealthPal API.postman_collection.json</span> (in repo root)</li>
</ul>
<h2 dir="auto" node="[object Object]">API Endpoints Structure &amp; Mapping to Features</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">All endpoints are versioned under <strong node="[object Object]">Base URL</strong>:
<span>http://localhost:8081/api/v1</span></p>






















































































































































































































































































































































































<div><div><div></div></div><div dir="auto" style="mask-image: linear-gradient(to right, black 85%, 92.5%, transparent 100%); mask-composite: add;"><div style="height: 100%; width: 1px; left: 0px; flex-shrink: 0;"></div>
Feature ID | Module | Method | Endpoint | Description | Auth Required | Notes
-- | -- | -- | -- | -- | -- | --
1.1 | Auth | POST | /auth/register | User Registration | No |  
1.2 | Auth | POST | /auth/login | User Login (returns JWT) | No |  
1.3 | Users | GET | /users/profile | View User Profile | Yes |  
1.3 | Users | PUT | /users/profile | Update User Profile | Yes |  
1.4 | Appointments | POST | /appointments | Book Appointment | Yes | Type: video/audio/chat
1.4 | Appointments | GET | /appointments | List User's Appointments | Yes |  
1.5 | Messaging | WS | /ws/appointments/{appointmentId} | Real-time Messaging (WebSocket) | Yes |  
1.6 | Translation | POST | /translate | Instant Translation (Arabic ↔ English) | Yes | Uses LibreTranslate
1.7-1.8 | Support Groups | POST | /support-groups | Create Support Group | Yes |  
1.7-1.8 | Support Groups | GET | /support-groups | List Support Groups | Yes |  
1.7-1.8 | Support Groups | POST | /support-groups/{id}/messages | Post Message in Group | Yes |  
1.9 | Appointments | POST | /appointments/anonymous | Book Anonymous Therapy Session | No |  
2.1 | Sponsorships | POST | /sponsorships | Create Sponsorship Case | Yes |  
2.2 | Sponsorships | GET | /sponsorships | View All Open Cases with Progress | No |  
2.3 | Sponsorships | GET | /sponsorships/{id} | View Single Case Details | No |  
2.4 | Donations | POST | /sponsorships/{id}/donate | Donate to Case (Anonymous option) | Optional |  
2.5 | Donations | GET | /sponsorships/{id}/donations | View Donations for a Case | Yes | Admin/Owner only
2.6 | Medicine Requests | POST | /medicine-requests | Request Medicine Delivery | Yes |  
2.7 | Medicine Requests | GET | /medicine-requests/pending | View Pending Requests (Admin/Volunteer) | Yes | Role-based
2.8 | Medicine Requests | PUT | /medicine-requests/{id}/fulfill | Mark as Delivered | Yes | Admin/Volunteer
2.9 | Equipment | POST | /equipment | Add Medical Equipment to Inventory | Yes | Admin
2.10 | Equipment | GET | /equipment | View Available Equipment | No |  
3.1 | Health Guides | POST | /guides | Create Health Guide/Article | Yes | Admin
3.2 | Health Guides | GET | /guides | View All Health Guides | No |  
3.3 | Health Guides | PUT | /guides/{id} | Update Guide | Yes | Admin
3.3 | Health Guides | DELETE | /guides/{id} | Delete Guide | Yes | Admin
3.4 | Webinars | POST | /webinars | Create Webinar | Yes | Admin
3.5-3.6 | Webinars | GET | /webinars | View All Webinars | No |  
3.6 | Webinars | GET | /webinars/{id} | View Webinar Details | No |  
3.7 | Workshops | POST | /workshops | Create Workshop | Yes | Admin
3.8-3.9 | Workshops | GET | /workshops | View All Workshops | No |  
3.9 | Workshops | GET | /workshops/{id} | View Workshop Details | No |  
3.10 | Medical Missions | POST | /missions | Create Medical Mission | Yes | Admin
3.11-3.12 | Medical Missions | GET | /missions | View All Medical Missions | No |  
3.12 | Medical Missions | GET | /missions/{id} | View Mission Details | No |  
3.13 | Health Alerts | GET | /alerts | View Active Public Health Alerts | No | Based on weather/AQI
4.1 | Weather | GET | /weather?city={city} | Get Current Weather | No | OpenWeatherMap
4.2 | Air Quality | GET | /air-quality?city={city} | Get AQI (PM2.5 & PM10) | No | External AQI API
4.3 | Recommendations | GET | /health-recommendations?city={city} | Auto Health Tips Based on Weather & AQI | No |  
4.4 | Translation | POST | /translate | Real-time Translation (LibreTranslate) | Yes |  

<div style="height: 100%; width: 1px; right: 0px; flex-shrink: 0;"></div></div></div>
<h3 dir="auto" node="[object Object]"></h3><!--EndFragment-->
</body>
</html>API Documentation – HealthPal (Full Implemented Features)
Group 1: Patient Care & Mental Health Support
1.1 User Registration
1.2 User Login
1.3 View & Update User Profile
1.4 Book Appointment (Video / Audio / Chat – Physical or Mental)
1.5 Real-time Messaging during Appointment
1.6 Instant Message Translation (Arabic ↔ English)
1.7 Create & Join Support Groups (Community Chat)
1.8 Post and View Messages in Support Groups
1.9 Anonymous Therapy Mode
Group 2: Financial & Resource Support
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
Group 3: Health Education & Community Events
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
Group 4: External APIs & Integrations
4.1 Get Current Weather for Any City
4.2 Get Air Quality Index (PM2.5 & PM10)
4.3 Get Automatic Health Recommendations Based on Weather & Air Quality
4.4 Real-time Translation Service (LibreTranslate – Arabic ↔ English)
Useful Links

Swagger UI (Live API Docs): [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html?referrer=grok.com)
OpenAPI JSON: [http://localhost:8081/v3/api-docs](http://localhost:8081/v3/api-docs?referrer=grok.com)
Postman Collection: HealthPal API.postman_collection.json (in repo root)

API Endpoints Structure & Mapping to Features
All endpoints are versioned under Base URL:
http://localhost:8081/api/v1






















































































































































































































































































































































































Feature IDModuleMethodEndpointDescriptionAuth RequiredNotes1.1AuthPOST/auth/registerUser RegistrationNo1.2AuthPOST/auth/loginUser Login (returns JWT)No1.3UsersGET/users/profileView User ProfileYes1.3UsersPUT/users/profileUpdate User ProfileYes1.4AppointmentsPOST/appointmentsBook AppointmentYesType: video/audio/chat1.4AppointmentsGET/appointmentsList User's AppointmentsYes1.5MessagingWS/ws/appointments/{appointmentId}Real-time Messaging (WebSocket)Yes1.6TranslationPOST/translateInstant Translation (Arabic ↔ English)YesUses LibreTranslate1.7-1.8Support GroupsPOST/support-groupsCreate Support GroupYes1.7-1.8Support GroupsGET/support-groupsList Support GroupsYes1.7-1.8Support GroupsPOST/support-groups/{id}/messagesPost Message in GroupYes1.9AppointmentsPOST/appointments/anonymousBook Anonymous Therapy SessionNo2.1SponsorshipsPOST/sponsorshipsCreate Sponsorship CaseYes2.2SponsorshipsGET/sponsorshipsView All Open Cases with ProgressNo2.3SponsorshipsGET/sponsorships/{id}View Single Case DetailsNo2.4DonationsPOST/sponsorships/{id}/donateDonate to Case (Anonymous option)Optional2.5DonationsGET/sponsorships/{id}/donationsView Donations for a CaseYesAdmin/Owner only2.6Medicine RequestsPOST/medicine-requestsRequest Medicine DeliveryYes2.7Medicine RequestsGET/medicine-requests/pendingView Pending Requests (Admin/Volunteer)YesRole-based2.8Medicine RequestsPUT/medicine-requests/{id}/fulfillMark as DeliveredYesAdmin/Volunteer2.9EquipmentPOST/equipmentAdd Medical Equipment to InventoryYesAdmin2.10EquipmentGET/equipmentView Available EquipmentNo3.1Health GuidesPOST/guidesCreate Health Guide/ArticleYesAdmin3.2Health GuidesGET/guidesView All Health GuidesNo3.3Health GuidesPUT/guides/{id}Update GuideYesAdmin3.3Health GuidesDELETE/guides/{id}Delete GuideYesAdmin3.4WebinarsPOST/webinarsCreate WebinarYesAdmin3.5-3.6WebinarsGET/webinarsView All WebinarsNo3.6WebinarsGET/webinars/{id}View Webinar DetailsNo3.7WorkshopsPOST/workshopsCreate WorkshopYesAdmin3.8-3.9WorkshopsGET/workshopsView All WorkshopsNo3.9WorkshopsGET/workshops/{id}View Workshop DetailsNo3.10Medical MissionsPOST/missionsCreate Medical MissionYesAdmin3.11-3.12Medical MissionsGET/missionsView All Medical MissionsNo3.12Medical MissionsGET/missions/{id}View Mission DetailsNo3.13Health AlertsGET/alertsView Active Public Health AlertsNoBased on weather/AQI4.1WeatherGET/weather?city={city}Get Current WeatherNoOpenWeatherMap4.2Air QualityGET/air-quality?city={city}Get AQI (PM2.5 & PM10)NoExternal AQI API4.3RecommendationsGET/health-recommendations?city={city}Auto Health Tips Based on Weather & AQINo4.4TranslationPOST/translateReal-time Translation (LibreTranslate)Yes