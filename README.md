# Patch Planner

Patch Planner is a region-specific vegetable garden planner for household food growing. It combines New Zealand planting calendars, household food estimates, local reminders, pest diagnosis rules, and live OpenWeatherMap data when an API key is configured.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create `.env.local`:

```bash
cp .env.example .env.local
```

3. Add your OpenWeatherMap API key:

```bash
OPENWEATHER_API_KEY=your_key_here
```

The app does not fake weather. If the key is missing, the Weather page and dashboard show setup guidance instead of invented data.

4. Run the app:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Adding Crops And Regions

- Add region metadata in `data/regions.ts`.
- Add crop records in `data/crops.ts`.
- Each crop has a `regions` object keyed by region id. Add sowing, transplant, and harvest month arrays for each supported region.
- The planner, calendar, crop detail pages, and calculator read from those shared records automatically.

## Weather Integration

Weather is fetched through `app/api/weather/route.ts`, which protects the server-side API key. The route calls OpenWeatherMap geocoding and One Call weather data, then `lib/weather.ts` turns forecast data into frost, rain, heat, and wind risk indicators.

## Persistence

Profiles, settings, and reminders use browser local storage. The reminder type includes enough fields to migrate to Supabase, Firebase, email, SMS, or push notifications later.
