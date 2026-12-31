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
- **Defect detection is Gemini 2.5 Flash**, prompted per image. It is not a
  custom-trained model, and there is no trained detector in this repository.
- If the AI call fails, the API returns an error and saves nothing. It does
  **not** invent a detection. (It used to: a failed call returned a hard-coded
  "Crack 93.5%" result and wrote it into the inspection history.)
- `GET /api/detect` returns randomised values and exists only as a UI demo
  feed. Do not read it as a real detection.

## Stack

React 19, TypeScript, Express, PostgreSQL (Neon), Gemini 2.5 Flash,
ESP32-CAM, Leaflet, Three.js.

## Running it

```bash
npm install
cp .env.example .env     # add GEMINI_API_KEY and DATABASE_URL
npm run dev
```

The ESP32-CAM proxy only accepts private network addresses, so it cannot be
pointed at an arbitrary host.
