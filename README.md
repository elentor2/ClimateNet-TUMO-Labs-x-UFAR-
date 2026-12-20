# ClimateNet – Device 7

An ESP32-based environmental monitoring station. It reads several sensors, timestamps the data with a real-time clock, and sends it as JSON to a cloud API every 15 minutes.

## What it measures

| Sensor | Measures |
|---|---|
| BME280 | Temperature, humidity, air pressure |
| SCD41 | CO₂ (plus temperature and humidity) |
| SPS30 | Particulate matter (PM1, PM2.5, PM4, PM10) |
| LTR390 | Ambient light and UV |
| RTC (DS3231-type) | Accurate timestamps |

All sensors are connected over I²C (SDA = GPIO 21, SCL = GPIO 22).

## How it works

1. The ESP32 starts and initializes every sensor.
2. Every 15 minutes it collects one set of measurements.
3. The data is packed into JSON and sent over HTTPS (Wi-Fi) to the API.

## Project structure

| File | Purpose |
|---|---|
| `ClimateNet_Device7.ino` | Main sketch |
| `cn7_config.h` | Pins, sensor addresses, interval, API URL |
| `cn7_secrets.h` | Wi-Fi name and password (**not uploaded to GitHub**) |
| `cn7_secrets.example.h` | Template for `cn7_secrets.h` |
| `cn7_bme280`, `cn7_scd41`, `cn7_sps30`, `cn7_ltr390`, `cn7_rtc` | One driver wrapper per sensor |
| `elen_network` | Wi-Fi connection and sending data to the API |
| `cn7_root_ca.h` | Root certificate for secure HTTPS |

## Setup

1. Install the Arduino IDE and add ESP32 board support.
2. Install these libraries (Library Manager):
   - Adafruit BME280, Adafruit LTR390
   - RTClib
   - Sensirion I2C SCD4x, Sensirion I2C SPS30
   - ArduinoJson
3. Copy `cn7_secrets.example.h` to `cn7_secrets.h` and enter your Wi-Fi details.
4. Check `cn7_config.h` (device name, API URL, interval).
5. Select your ESP32 board and upload.
6. Open Serial Monitor at **115200 baud** to see the readings.

## Author

Elen Torosyan – Computer Science student, French University in Armenia
