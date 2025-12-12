# External APIs Used in HealthPal

## 1. Weather & Air Quality API
- **Provider**: Open-Meteo (100% free, open-source, no API key required)
- **Base URLs**:
  - Geocoding: https://geocoding-api.open-meteo.com/v1/search
  - Weather Forecast: https://api.open-meteo.com/v1/forecast
  - Air Quality: https://air-quality-api.open-meteo.com/v1/air-quality
- **Endpoints in HealthPal**:
  - GET `/api/v1/external/weather/{city}` → Current & forecast weather
  - GET `/api/v1/external/air-quality/{city}` → PM2.5, PM10, and other pollutants
  - GET `/api/v1/external/health-recommendations/{city}` → Auto-generated health tips based on weather & AQI
- **Features**: Worldwide coverage, hourly forecasts, no authentication needed.

## 2. Translation API
- **Provider**: LibreTranslate (free & open-source)
- **Instance used**: https://libretranslate.de (public instance – no key needed)
- **Endpoint in HealthPal**:
  - POST `/api/v1/consultations/translate` (used automatically in real-time messaging)
- **Supported**: Arabic ↔ English (instant in appointments & support groups)
- **Fallback**: Returns original message + “[Translation failed]” if service is down

## Rate Limits & Reliability
- Both services have very high rate limits (>1000 requests/minute typically).
- All external calls wrapped in try-catch with proper error handling → App never crashes.
- Weather & air quality data cached (refreshed every 15–30 minutes) to reduce calls.
- Retry logic implemented for temporary failures.

## Future-Proofing (Optional Upgrades)
- Easy switch to paid providers (e.g., OpenWeatherMap, DeepL, Google Translate) by changing one line in `application.yml` – no code changes needed.
- All integrations are fully implemented, tested, and production-ready.