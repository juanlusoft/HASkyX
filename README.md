# HASkyX — SkyX Weather Station integration for Home Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Integrate your **SkyX (Sky100)** DePIN weather station into **Home Assistant** using the official SkyXGlobal API. This repository provides drop-in YAML configuration files, template sensors, and an optional ESPHome LED matrix display example — all with zero hard-coded credentials.

---

## Table of Contents

- [What is SkyX / Sky100?](#what-is-skyx-fn--sky100)
- [Prerequisites](#prerequisites)
- [Getting Your API Credentials](#getting-your-api-credentials)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [File Reference](#file-reference)
  - [REST Sensor (`configuration/sensor_skyx.yaml`)](#rest-sensor-configurationsensor_skyxyaml)
  - [Template Sensors (`configuration/template_sensors.yaml`)](#template-sensors-configurationtemplate_sensorsyaml)
  - [LED Matrix Display (`esphome/led_matrix_example.yaml`)](#led-matrix-display-esphomeled_matrix_exampleyaml)
- [ESPHome LED Matrix Display](#esphome-led-matrix-display)
- [Security Notice](#security-notice)
- [License](#license)

---

## What is SkyX / Sky100?

**SkyX** (also marketed as **Sky100**) is a decentralized physical infrastructure network (**DePIN**) weather station. It measures:

| Measurement      | Sensor       | Unit       |
|------------------|--------------|------------|
| Temperature      | `t`          | °C         |
| Humidity         | `h`          | %          |
| Barometric Pressure | `p`       | hPa        |
| Wind Speed (max) | `wmax`      | m/s        |
| Wind Speed (min) | `wmin`      | m/s        |
| Wind Speed (avg) | `wav`       | m/s        |
| Wind Level       | `wl`        | Beaufort   |
| Battery Voltage  | `state.bat`  | V          |
| Signal Strength  | `state.rssi` | dBm        |

The station reports to the SkyXGlobal cloud platform, and its data can be retrieved via a public REST API.

---

## Prerequisites

Before you begin, make sure you have:

- **A running Home Assistant instance** with internet access (core or supervised — any version 2023.x or later works).
- **Your SkyX device serial number (SN)** — printed on the device label and visible in the SkyX mobile app under device info.
- **Your SkyX API authentication token** — obtained from the SkyXGlobal web dashboard (see below).
- **Basic familiarity** with editing Home Assistant YAML configuration files.

---

## Getting Your API Credentials

1. **Register / Log in** at [skyxglobal.com](https://skyxglobal.com).
2. Navigate to the **Devices** section from the dashboard sidebar.
3. Click on your SkyX / Sky100 device to open its details page.
4. Scroll down to the **API** section.
5. Copy the **Auth Token** (a long alphanumeric string). This is your `YOUR_AUTH_TOKEN`.
6. Copy the **Serial Number** (e.g., `SKY-XXXXXXXXXXXX`). This is your `YOUR_DEVICE_SN`.

> ⚠️ **Keep your token secret.** Anyone with your token and SN can read your weather station data. Never commit the real values to version control.

---

## Quick Start

1. **Clone this repository** (or download the files manually):

   ```bash
   git clone https://github.com/fmolerofenix/HASkyX.git
   cd HASkyX
   ```

2. **Replace placeholders** in `configuration/sensor_skyx.yaml`:
   - `YOUR_DEVICE_SN` → your actual device serial number
   - `YOUR_AUTH_TOKEN` → your actual API auth token

   **Alternatively**, use Home Assistant's [secrets system](https://www.home-assistant.io/docs/configuration/secrets/) for better security:

   ```yaml
   # secrets.yaml
   skyx_device_sn: "SKY-XXXXXXXXXXXX"
   skyx_auth_token: "your-actual-token-here"
   ```

   Then in `sensor_skyx.yaml`:
   ```yaml
   resource_template: "https://api.skyxglobal.com/api/v1/pub/device/last/report/!secret skyx_device_sn"
   headers:
     x-auth: !secret skyx_auth_token
   ```

3. **Copy the configuration files to your Home Assistant config directory:**

   ```bash
   cp configuration/sensor_skyx.yaml /path/to/your/ha-config/
   cp configuration/template_sensors.yaml /path/to/your/ha-config/
   ```

4. **Include the files** in your `configuration.yaml`:

   ```yaml
   sensor: !include sensor_skyx.yaml
   template: !include template_sensors.yaml
   ```

5. **Restart Home Assistant** or reload core configuration via **Settings → System → Restart**.

6. **Verify entities** appear in **Settings → Devices & Services → Entities**. You should see:
   - `sensor.skyx_fn_data` (raw REST sensor)
   - `sensor.skyx_temperature`
   - `sensor.skyx_humidity`
   - `sensor.skyx_pressure`
   - `sensor.skyx_wind_max`
   - `sensor.skyx_wind_avg`
   - `sensor.skyx_wind_level`
   - `sensor.skyx_battery`
   - `sensor.skyx_rssi`

That's it! You can now use these sensors in dashboards, automations, and Lovelace cards.

---

## Project Structure

```
HASkyX/
├── .gitignore                          # Excludes secrets, env, pycache
├── LICENSE                             # MIT license
├── README.md                           # This file
├── configuration/
│   ├── sensor_skyx.yaml                # REST sensor fetching SkyX API data
│   └── template_sensors.yaml           # Individual sensors from attributes
└── esphome/
    └── led_matrix_example.yaml         # ESPHome LED matrix display template
```

---

## File Reference

### REST Sensor (`configuration/sensor_skyx.yaml`)

Fetches the latest weather report from the SkyXGlobal API every 5 minutes (`scan_interval: 300` seconds).

- **Method:** GET
- **Headers:** `x-auth: YOUR_AUTH_TOKEN`
- **JSON path:** `$.data` — extracts the measurement object
- **Attributes extracted:** `t`, `h`, `p`, `wmax`, `wmin`, `wav`, `wl`, `state`
- **Value template:** returns the timestamp `ts` from the API as the sensor state

### Template Sensors (`configuration/template_sensors.yaml`)

Each template sensor pulls a single value from `state_attr('sensor.skyx_fn_data', ...)`:

| Entity                   | Attribute | Device Class      | Unit |
|--------------------------|-----------|-------------------|------|
| `sensor.skyx_temperature` | `t`       | temperature       | °C   |
| `sensor.skyx_humidity`    | `h`       | humidity          | %    |
| `sensor.skyx_pressure`    | `p`       | pressure          | hPa  |
| `sensor.skyx_wind_max`    | `wmax`    | wind_speed        | m/s  |
| `sensor.skyx_wind_avg`    | `wav`     | wind_speed        | m/s  |
| `sensor.skyx_wind_level`  | `wl`      | *(none)*          | Bft  |
| `sensor.skyx_battery`     | `bat`     | voltage           | V    |
| `sensor.skyx_rssi`        | `rssi`    | signal_strength   | dBm  |

The battery and RSSI values are nested inside the `state` object of the API response. The template accesses them via `state_attr('sensor.skyx_fn_data', 'state').bat` (dot notation).

### LED Matrix Display (`esphome/led_matrix_example.yaml`)

See the dedicated section below.

---

## ESPHome LED Matrix Display

This repository includes a **reference template** (`esphome/led_matrix_example.yaml`) for displaying SkyX weather data on an **8×32 MAX7219 LED matrix** using ESPHome.

> ⚠️ **This is a TEMPLATE — not a plug-and-play solution.** You MUST adapt it to your specific hardware, pinout, display type, and scrolling preferences.

### What the example does

1. A **Home Assistant automation** (included as a commented example) periodically formats the current weather readings into a text string.
2. An **`input_text.skyx_display`** entity stores that formatted string.
3. An ESPHome **`text_sensor`** reads `input_text.skyx_display` via the native HA API.
4. The **MAX7219 display lambda** scrolls the text from right to left across the 8×32 matrix.

### What you need to adapt

- **Display hardware:** If you're not using a MAX7219, replace the `display` platform and lambda.
- **Pin assignments:** Change `cs_pin`, `clk_pin`, `mosi_pin`, `miso_pin` to match your wiring.
- **Font:** The example uses the built-in 5×7 font. For larger or custom fonts, add a `font:` entry pointing to a `.pcf` or `.bdf` file.
- **Scroll speed:** Adjust the `interval: 150ms` value to make scrolling faster or slower.
- **Display size:** If your matrix has a different resolution, update `num_chips` and the scroll boundaries in the lambda.

### How to get started with the LED display

1. Set up the `input_text.skyx_display` helper in Home Assistant (example in the YAML header comments).
2. Create an automation to update the display text on a timer (example included).
3. Flash the ESPHome firmware to your ESP32/ESP8266 board.
4. Wire the MAX7219 module as described in the YAML file.
5. Once online, the display will begin showing scrolling weather data.

---

## Security Notice

- **Never commit real API tokens, serial numbers, or passwords** to Git. This repository is public.
- Use Home Assistant's [`secrets.yaml`](https://www.home-assistant.io/docs/configuration/secrets/) mechanism to keep credentials out of your main YAML files.
- The `.gitignore` included in this repo excludes `secrets.yaml`, `*.secret.yaml`, and `.env` to help prevent accidental leaks.
- If you accidentally commit real credentials, rotate them immediately via the SkyXGlobal dashboard.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

*Built for the SkyX / Sky100 DePIN community. Not affiliated with SkyXGlobal.*
