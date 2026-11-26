# HydroPulse – Pico telemetry dashboard

A redesigned dashboard theme using the existing Flask `/api/ingest`, `/api/status`, `/api/history`, and `/health` routes. This bundle is a separate copy; it does not overwrite your original repository.

## Files
- `backend/app.py`: Flask API and server
- `backend/static/index.html`: new dashboard theme
- `pico/main.py`: your Pico sensor/control code with periodic telemetry reporting added

## Run backend locally
1. Install Python 3 and open a terminal in `backend`.
2. Install dependencies: `pip install -r requirements.txt`
3. Set the ingest key in your environment. For PowerShell: `$env:INGEST_KEY="choose-a-long-random-key"`
4. Run: `python app.py`
5. Visit `http://127.0.0.1:8080`.

## Configure Pico
Edit the four configuration values near the top of `pico/main.py`:
- Wi-Fi SSID and password
- `API_URL` (the deployed backend's `/api/ingest` URL)
- `INGEST_KEY` (must match the backend's `INGEST_KEY`)

Do not commit Wi-Fi credentials or API keys to a public repository. Use a private file/secret handling approach and replace any key that has been exposed.

## Deployment
The copied `render.yaml` and `Procfile` retain the project's Render deployment setup. Configure `INGEST_KEY` as a secret environment variable in the hosting dashboard. Use one backend worker because the current storage is in-memory.

## Data notes
- `distance_mm` is the ultrasonic measurement converted from centimeters.
- `water_depth_cm` is derived from the code's tank reference distance (11.7 cm).
- `level_pct` is a derived estimate (water depth divided by that reference), not an independently calibrated tank-volume measurement.
- `motor_on`/`motor_running` indicate the software output state, not confirmed physical motor operation; the code has no current sensor.
- This dashboard is telemetry-only and has no remote actuator controls.
- The backend's history is in memory and clears when the server restarts.

## Test
Start the backend and use the original `simulate_pico.py` from your project with the backend URL and key. That simulator is only for software testing; it does not represent real sensor measurements.
"# Final_final1000" 
