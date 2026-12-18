# Smart Greenhouse

**Klimaregelung mit ESP32 und Webanwendung**

> **Kurzbeschreibung (DE):** Automatisiertes Gewächshaussystem. Ein ESP32 erfasst Temperatur und Luftfeuchtigkeit und schaltet Lüfter, Heizung und Bewässerungspumpe. Die Steuerlogik läuft auf einem Node.js-Server (Render). Benutzerkonten und Daten liegen in Supabase (PostgreSQL). Über ein React-Dashboard lässt sich das System live überwachen und manuell oder automatisch steuern.

**Live demo:** https://greenhouse-frontend-rior.onrender.com
*(The backend runs on a free Render plan and goes to sleep when idle. The first request can take 30–60 seconds.)*

---

## What it does

An ESP32 reads the climate inside a greenhouse and switches a fan, a heater and an irrigation pump. You pick a crop (tomato, cucumber, ...) and the system keeps the temperature inside that crop's target range on its own. Nobody has to switch anything by hand, but every relay can still be overridden manually from the dashboard.

The ESP32 itself contains no decision logic. It sends sensor readings to a server and executes the commands it receives back. Because of this, crop profiles and control rules can be changed without re-flashing the board.

## Features

- **Automatic climate control** based on crop profiles with target ranges (tomato, cucumber, lettuce, bell pepper built in, custom crops can be added, edited and deleted)
- **Hysteresis control** so relays don't flick on and off around a threshold, with an adaptive part that reacts to the recent temperature trend and to daytime
- **Live dashboard** (React) with analog-style gauges, manual / auto mode per relay, a sensor history chart and a device online/offline indicator
- **User accounts** (Supabase Auth): every user creates their own greenhouse(s) and only sees their own data. Password reset by email.
- **Per-greenhouse API key** that the ESP32 uses to identify itself to the server
- **Admin panel**: list of users and greenhouses, rename / delete greenhouses, regenerate API keys, read contact messages
- **Resilient firmware**: automatic WiFi and server reconnect, and a watchdog restart if the connection stays down for 2 minutes
- **Alarms**: optional buzzer on the ESP32 for dangerous conditions, and an optional e-mail alert when a device has been offline for 15 minutes
- **Public landing page** with a contact form and a small project assistant (LLM, limited to questions about this project)
- **Optional sensors** already supported in the firmware, backend and dashboard (see [Hardware](#hardware))

## Architecture

```
┌──────────────────────┐   secure WebSocket   ┌──────────────────────────┐        ┌─────────────────────┐
│  ESP32               │ <------------------> │  Node.js server          │ <----> │  Supabase           │
│  sensors + relays    │   sensor data /      │  decision engine         │        │  PostgreSQL + Auth  │
│  (Arduino C++)       │   relay commands     │  REST API + WebSocket    │        └─────────────────────┘
└──────────────────────┘                      │  (hosted on Render)      │
                                              └─────────────▲────────────┘
                                                            │ REST + WebSocket (JWT)
                                              ┌─────────────┴────────────┐
                                              │  React dashboard (Vite)  │
                                              └──────────────────────────┘
```

1. The ESP32 connects over WSS, identifies itself with its greenhouse API key and sends sensor readings every 5 seconds.
2. The server runs the control engine for that greenhouse and answers with the new relay states.
3. The same result is pushed to every dashboard that is open for that greenhouse.
4. Current state and history are stored in PostgreSQL.

## Tech stack

| Part | Technology |
|---|---|
| Firmware | ESP32, Arduino C++, WebSockets, ArduinoJson |
| Backend | Node.js, Express, `ws`, `express-rate-limit` |
| Database / Auth | Supabase (PostgreSQL, Row Level Security, Supabase Auth) |
| Frontend | React, Vite, Recharts |
| Hosting | Render (backend and static frontend) |

## How the control logic works

The logic lives in `backend/controlEngine.js`.

- **Fan:** switches on when the temperature reaches the crop's maximum. It switches off again only after the temperature has dropped by a safety margin (hysteresis, 1.5 °C by default). On hot daytime periods, when the temperature has been hovering near the maximum and is not actually falling, the margin is doubled so the fan doesn't stop just to start again a few minutes later.
- **Heater:** switches on at the crop's minimum temperature and off again after the same kind of margin.
- **Fan and heater are never on at the same time.**
- **Pump:** switches on when soil moisture drops below the crop's minimum and off at its maximum. It never runs while the tank level is reported as low. Without a soil moisture sensor, the pump is not controlled automatically.
- **Manual override:** each relay can be forced on or off from the dashboard. Switching back to *Auto* resets that relay so the engine decides again from the current readings.
- **Daytime** is taken from the light sensor if one is connected, otherwise from the clock (07:00–19:00).
- **Humidity** is measured and shown against the crop's target range. There is no humidifier or dehumidifier yet, so humidity is monitored, not actively regulated.

## Hardware

Used and tested: ESP32 dev board, DHT11 temperature/humidity sensor, 3-channel 5 V relay module (active LOW).

| Function | GPIO |
|---|---|
| DHT11 (temperature, humidity) | 15 |
| Relay – fan | 17 |
| Relay – heater | 4 |
| Relay – irrigation pump | 16 |
| Buzzer (optional) | 13 |

**Wiring notes**
- The relay module is active LOW (a LOW signal engages the relay) and is powered from its own 5 V supply, not from the ESP32's regulator. The grounds of both supplies are connected.
- Connect the devices to the relay's **NO** (normally open) contact, so everything stays off if the controller loses power or restarts.

**Optional sensors** are implemented in the firmware behind compile-time flags (`HAS_...`, all set to `0` by default). To enable one, wire it, set its flag to `1` and re-upload.

| Sensor | Flag | Pin(s) |
|---|---|---|
| Water flow (pulse flow meter) | `HAS_WATER_FLOW_SENSOR` | 34 |
| Water tank level (ultrasonic) | `HAS_TANK_LEVEL_SENSOR` | 25 / 26 |
| Light (BH1750, I2C) | `HAS_LIGHT_SENSOR` | 21 / 22 |
| Wind speed (pulse anemometer) | `HAS_WIND_SENSOR` | 35 |
| CO2 (MH-Z19B, UART) | `HAS_CO2_SENSOR` | 27 / 14 |
| Outside temperature (DHT22) | `HAS_OUTSIDE_TEMP_SENSOR` | 33 |
| Soil pH (analog probe) | `HAS_PH_SENSOR` | 32 |
| Soil EC (analog probe) | `HAS_EC_SENSOR` | 36 |
| Rain (digital module) | `HAS_RAIN_SENSOR` | 39 |
| UV (analog) | `HAS_UV_SENSOR` | 37 |
| Barometric pressure (BMP280, I2C) | `HAS_PRESSURE_SENSOR` | 21 / 22 |
| Alarm buzzer (passive) | `HAS_BUZZER` | 13 |

Calibration constants for these sensors are at the top of `greenhouse.ino` and need to be adjusted for the specific sensor model.

## Project structure

```
.
├── backend/            Node.js server: REST API, WebSocket, control engine
│   ├── server.js
│   ├── controlEngine.js
│   └── package.json
├── frontend/           React dashboard (Vite)
│   └── src/
├── firmware/
│   └── greenhouse.ino  ESP32 firmware
└── database/           SQL scripts for Supabase
```

## Setup

### 1. Database (Supabase)

1. Create a Supabase project.
2. In the SQL editor, run the scripts from `database/` in this order: the base schema, then `contact_messages`, then the sensor column scripts. The last statement of the base schema makes your own account an admin. Put your e-mail address there and run it after you have signed up.
3. Copy the project URL, the publishable (anon) key and the secret (service role) key.

Row Level Security is enabled on every table and no public policies exist. Only the backend, using the secret key, reads and writes data.

### 2. Backend

```bash
cd backend
npm install
npm start
```

Environment variables:

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_KEY` | Supabase **secret** key (backend only, never in the frontend) |
| `GROQ_API_KEY` | Optional. Enables the project assistant on the landing page |
| `RESEND_API_KEY` | Optional. Enables the "device offline" e-mail alert |
| `PORT` | Optional, defaults to 3001 |

Add your frontend's address to `ALLOWED_ORIGINS` in `server.js`, otherwise browsers will be blocked by CORS.

Deploying on Render: *Web Service*, build command `npm install`, start command `node server.js`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Create a `.env` file in `frontend/`:

```
VITE_BACKEND_HOST=your-backend.onrender.com
VITE_BACKEND_PORT=443
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-publishable-key
```

For a production build use `npm run build` and host the `dist` folder (on Render as a *Static Site*, set the same variables there).

### 4. Firmware

1. Install the ESP32 board package in the Arduino IDE (the buzzer code uses the LEDC API of core 3.x).
2. Install the libraries: *DHT sensor library* + *Adafruit Unified Sensor*, *WebSockets* (Markus Sattler), *ArduinoJson*. Only if you enable the matching sensors: *BH1750*, *MH-Z19*, *Adafruit BMP280*.
3. In `greenhouse.ino`, set `WIFI_SSID`, `WIFI_PASSWORD`, `SERVER_HOST` and `GREENHOUSE_API_KEY`.
4. Upload. The serial monitor (115200 baud) shows the connection status and every reading that is sent.

The API key of a greenhouse is shown in the admin panel and in the `greenhouses` table in Supabase.

## API overview

All routes except the ones marked *public* need a Supabase session token (`Authorization: Bearer <token>`).

| Route | Description |
|---|---|
| `POST /api/contact` | *Public.* Contact form (rate limited) |
| `POST /api/ask-ai` | *Public.* Project assistant (rate limited) |
| `GET / POST /api/greenhouses` | List / create the user's greenhouses |
| `PATCH /api/greenhouses/:id` | Rename |
| `GET /api/greenhouses/:id/status` | Current state |
| `GET /api/greenhouses/:id/history` | Last 500 readings |
| `GET / POST /api/greenhouses/:id/profiles` | List / create or edit crop profiles |
| `DELETE /api/greenhouses/:id/profiles/:profileId` | Delete a crop profile |
| `POST /api/greenhouses/:id/profiles/active` | Select the active crop |
| `POST /api/greenhouses/:id/control` | Set a relay to `on`, `off` or `auto` |
| `/api/admin/*` | Admin only: users, API keys, greenhouses, messages |

WebSocket messages: `identify`, `sensor_data` (ESP32 to server), `command` (server to ESP32), `status_update` and `esp32_status` (server to dashboard).

## Security

- Every request and every WebSocket login is checked against Supabase Auth on the server, and the greenhouse is checked against its owner.
- The ESP32 authenticates with a per-greenhouse API key that can be regenerated by an admin.
- The secret database key exists only on the backend. The browser only ever gets the publishable key.
- CORS is limited to an allow-list, and the public endpoints are rate limited.
- Sessions in the dashboard expire after a fixed time, even if the tab stays open.

## Status and limitations

- Verified on real hardware: ESP32 + DHT11 + three relays.
- The additional sensors and the buzzer are implemented but have not been tested with the real parts yet.
- The backend is on a free hosting plan, so the first request after a pause is slow.
- Humidity is monitored but not controlled (no actuator).
- There are no automated tests yet. The control engine (`controlEngine.js`) is the first candidate for unit tests.
- One ESP32 per greenhouse.

## Author

Mohammadmahdi Heibatian Ghalehsalimi
GitHub: https://github.com/mohammadmahdi-heibatian · mohammadmahdi.heibatian@gmail.com
