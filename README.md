# AquaSentinel

The web control room for an underwater inspection robot: a live camera link,
AI image inspection, mission controls, a map route planner, an interactive 3D
model of the robot, saved inspection history and PDF reports.

## Credit

The **robot** was designed and built by a student team at RajaRajeswari College
of Engineering (RRCE), Bengaluru. The team won first prize with it at
INNOVEX 2026, RRCE's project exhibition, on 3 November 2026.

**Dashboard software: Srinivas R C.**

## What is real, and what is not

Be clear about this before demoing it:

- **Sensor readings in the public demo are simulated.** pH, temperature,
  turbidity, depth and battery are generated values, not live telemetry.
- **Detection accuracy has not been measured on a labelled dataset.** The
  percentage shown in the UI is the model's own confidence, not a measured score.
- **Defect detection is Gemini 3.5 Flash-Lite**, prompted per image. It is not a
  custom-trained model, and there is no trained detector in this repository.
- If the AI call fails, the API returns an error and saves nothing. It does
  **not** invent a detection.
- `GET /api/detect` returns randomised values and exists only as a UI demo
  feed. Do not read it as a real detection.

## Stack

React 19, TypeScript, Express, PostgreSQL (Neon), Gemini 3.5 Flash-Lite,
ESP32-CAM, Leaflet, Three.js.

## Running it

```bash
npm install
cp .env.example .env
npm run dev
```

### Environment variables

Every variable in `.env.example`:

| Variable | What it is |
|---|---|
| `GEMINI_API_KEY` | Google Gemini key. Without it, image analysis returns an error — it does not fall back to a fake result. |
| `APP_URL` | Base URL the app is served from. |
| `RATE_LIMIT_WINDOW_MS` | Rate-limit window, in milliseconds. |
| `RATE_LIMIT_MAX_REQUESTS` | Requests allowed per window. |
| `LOG_LEVEL` | Logger verbosity. |
| `VITE_SUPABASE_URL` | Supabase project URL (client-side). |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon key (client-side). |
| `HF_API_TOKEN` | Hugging Face token. |
| `DATABASE_URL` | Neon Postgres connection string for the inspection history. Without it history is in-memory and lost on restart. |
| `JWT_SECRET` | Signs the session token from `/api/auth/login`. Leave empty only for local development; the server warns and uses an insecure default. |

The ESP32-CAM proxy only accepts private network addresses, so it cannot be
pointed at an arbitrary host.
