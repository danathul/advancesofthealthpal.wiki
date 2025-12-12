# External APIs Used in HealthPal

### 1. Weather API
- **Provider**: Open-Meteo (100% free, no API key required)  
- **Base URLs used**:  
  - Geocoding: https://geocoding-api.open-meteo.com/v1/search  
  - Weather Forecast: https://api.open-meteo.com/v1/forecast  
  - Air Quality: https://air-quality-api.open-meteo.com/v1/air-quality  
- **Endpoints in HealthPal**:  
  - `GET /api/v1/external/weather/{city}` → current weather  
  - `GET /api/v1/external/air-quality/{city}` → PM2.5 & PM10  
  - `GET /api/v1/external/health-recommendations/{city}` → auto-generated health tips  
- **No authentication needed** – works worldwide

### 2. Translation API
- **Provider**: LibreTranslate (free & open-source)  
- **Instance used**: https://libretranslate.de (public instance – no key needed)  
- **Endpoint in HealthPal**:  
  - `POST /api/v1/consultations/translate` (used automatically by messaging)  
- **Supported directions**: Arabic ↔ English  
- **Fallback**: returns original message + “[Translation failed]” if service is down

### Rate Limits & Reliability
- Both services have very high rate limits (>1000 requests/minute).  
- All calls are wrapped in try-catch → never crash the app.  
- Weather & air-quality data refreshed every 15–30 minutes automatically.

### Future-Proofing (Optional Upgrades)
- Switching to paid providers (OpenWeatherMap, DeepL, Google Translate, etc.) requires only changing one line in `application.yml` – no code changes needed.

All external integrations are fully implemented and production-ready.

---

**Pages (6)**  
• [Home](../README.md)  
• [api-documentation.md](api-documentation.md)  
• [Architecture](Architecture.md)  
• [Database-Schema.md](Database-Schema.md)  
• [External-APIs.md](External-APIs.md) ← you are here  
• [Testing.md](Testing.md)