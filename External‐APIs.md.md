# External APIs Used in HealthPal

### 1. Weather API
- **Provider**: Open-Meteo (100% free, no API key required)  
- **Base URLs used**:
  - Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
  - Weather Forecast: `https://api.open-meteo.com/v1/forecast`
  - Air Quality: `https://air-quality-api.open-meteo.com/v1/air-quality`
- **Endpoints in HealthPal**:
  - `GET /api/v1/external/weather/{city}` → current weather
  - `GET /api/v1/external/air-quality/{city}` → PM2.5 & PM10
  - `GET /api/v1/external/health-recommendations/{city}` → auto-generated health tips based on temperature & air quality
- **No authentication needed** – works worldwide coverage

### 2. Translation API
- **Provider**: LibreTranslate (free & open-source)
- **Instance used**: https://libretranslate.de (public instance – no key needed)
- **Endpoint in HealthPal**:
  - `POST /api/v1/consultations/translate` (used internally by messaging system)
- **Supported directions**: Arabic ↔ English (auto-detect + forced ar/en)
- **Fallback**: if the service is down, the original message is returned with “[Translation failed]”

### Rate Limits & Reliability
- Both services are free public instances and have generous rate limits (>1000 req/min).
- All external calls are wrapped with try-catch and return friendly JSON errors instead of crashing the app.
- Weather & air-quality data updates every 15–30 minutes automatically from Open-Meteo.

### Future-Proofing (Optional Upgrades)
- Can be switched instantly to paid providers (OpenWeatherMap, Google Translate, WeatherAPI.com, DeepL) by only changing one URL in `application.yml` or environment variables – no code changes needed.

All external integrations are already fully implemented and working in production-ready mode.