# AGRITWIN Smart Field Box — ESP32 Firmware

**CIE 448 — IoT Systems Engineering | Team 08 | G2 Connected Prototype**

Arduino firmware for a single-node IoT system targeting small zucchini greenhouses in Egypt. The current firmware collects environmental and soil measurements, evaluates local irrigation rules, detects faults and uploads records to Firebase. G3 will extend the system with local ML-based powdery mildew risk prediction and farmer warnings.

## 1. Repository files

| File | Purpose |
| --- | --- |
| `sketch_nov30a.ino` | Main ESP32 Arduino firmware |
| `secrets.example.h` | Configuration template with placeholder credentials |
| `.gitignore` | Excludes the private `secrets.h` file |
| `README.md` | Project description and setup instructions |

## 2. Hardware and interfaces

| Component | Measurement / function | ESP32 interface |
| --- | --- | --- |
| BMP180 | Temperature (°C), pressure (hPa) | I²C: SDA 21, SCL 22 |
| DHT11 | Relative humidity (%), backup temperature | GPIO 4 |
| Soil moisture probe | Relative moisture index (%) | ADC GPIO 35 |
| Rain sensor | Wetness index (%) | ADC GPIO 34 |
| RS485 NPK probe + MAX485 | Nitrogen, phosphorus, potassium (mg/kg estimates) | UART2: RX 16, TX 17, DE/RE 32 |
| Irrigation relay | Solenoid valve command | GPIO 25 |
| Auxiliary relay | Reserved output | GPIO 26 |
| Green / red lamps | Operating / fault indicators | GPIO 27 / 14 |

RS485 uses Modbus RTU, slave address 1, 9600 baud, 8N1. The NPK registers start at `0x001E`. Relay outputs are active-low. The G1 power design uses a 12 V DC supply and a buck converter for low-voltage electronics. Keep mains wiring isolated and use appropriate drivers, protection and voltage levels. Disconnect the physical valve during initial firmware tests.

## 3. Firmware architecture

The firmware uses five FreeRTOS tasks. Sensor acquisition and local control are separated from Wi-Fi/Firebase communication so local decisions do not require internet access.

| Task | Core | Priority | Function |
| --- | --- | --- | --- |
| `valveSafetyTask` | 1 | 5 | Valve timeout and control-stall protection |
| `controlTask` | 1 | 4 | Irrigation decisions and cloud record generation |
| `sensorTask` | 1 | 3 | Acquisition, filtering and sensor checks |
| `cloudTask` | 0 | 2 | Wi-Fi, NTP, Firebase and backlog upload |
| `statusLampTask` | 1 | 1 | Fault indication |

Queues exchange readings and cloud records; mutexes protect shared valve state and logging. A 60-second task watchdog is configured. The firmware commands the valve closed at startup.

## 4. Sampling and processing

| Operation | Configured timing |
| --- | --- |
| Sensor acquisition and irrigation evaluation | Every 30 seconds / on new snapshot |
| Cloud record generation (latest and historical) | Every 15 minutes; first record immediately |
| Cloud task scheduling period | 2 seconds |
| Valve safety checks | 200 ms |
| Lamp updates | 1 second |
| Wi-Fi retry interval | 30 seconds |

Analog and BMP180 measurements use five samples with a trimmed mean. NPK readings use offset and scale conversions and Modbus retries. Fault checks include ADC rail and spread checks, invalid humidity and temperature values, and sensor communication failures. These are firmware checks, not proof of laboratory accuracy. Soil moisture is a relative index until soil-specific calibration is completed; NPK conversions also need reference validation.

## 5. Local irrigation control

The current firmware evaluates soil moisture, temperature, humidity, rain and NPK readings using decision rules. It includes a 3-minute valve run limit, 30-minute cooldown, maximum 10 cycles per day, scheduled watering windows, critical-dry override and moisture-response monitoring. Invalid soil readings, stale control data and other lockout conditions can close or block the valve.

The existing thresholds are prototype settings, not validated zucchini agronomic thresholds. In particular, the low-NPK watering rule requires review: watering alone does not correct nutrient deficiencies. Rain and humidity rules also need evaluation for covered greenhouses. Physical valve movement and safe field operation require separate testing.

## 6. Firebase communication and data contract

Current network: Wi-Fi (2.4 GHz); application communication: Firebase Realtime Database over HTTPS. NTP provides device time when synchronized. The firmware uses the fixed field identifier `field_1`.

```text
Sensors -> ESP32 -> Wi-Fi / HTTPS -> Firebase -> Farmer dashboard (application layer)
```

| Firebase path | Purpose |
| --- | --- |
| `/fields/field_1/latest` | Latest uploaded record |
| `/fields/field_1/logs` | Historical records |
| `/fields/field_1/latency_benchmark` | Cloud timestamp-write benchmark |

The JSON records contain `timestamp_iso`, `timestamp_epoch_ms`, `server_timestamp`, `uptime_s`, `record_seq`, `buffered`, and the following nested groups:

| Group | Fields |
| --- | --- |
| `environment` | `temperature_c`, `humidity_percent`, `pressure_hpa`, `rain_percent` |
| `soil` | `moisture_percent`, `nitrogen_mgkg`, `phosphorus_mgkg`, `potassium_mgkg` |
| `valve` | `is_open`, `status_reason`, `irrigation_lockout`, `cycles_today` |
| `latency` | `boot_cloud_rtt_ms`, `last_cloud_rtt_ms`, `local_mcu_to_valve_us` |
| `health` | Sensor and Wi-Fi flags, lamp states, reset information, buffered and dropped record counts |

Invalid readings are intended to be represented as null/missing fields rather than valid measurements. Before NTP synchronization, device timestamps may be invalid; Firebase server timestamps provide reception time. The valve command path is local: ESP32 decision logic -> GPIO 25 -> relay -> valve. Remote manual commands and a dashboard application are not implemented in this sketch.

The RAM queue holds up to 96 historical records (nominally 24 hours at the configured interval). Backlog records are uploaded when connectivity returns; the queue is not persistent across reboot or power loss, and records can be dropped when full.

## 7. Setup and run

1. Install Arduino IDE and the Espressif ESP32 board package using Boards Manager.
2. Install the Arduino libraries: **Adafruit BMP085 Library**, **DHT sensor library** (and its dependencies), **ModbusMaster**, and **Firebase Arduino Client Library for ESP8266 and ESP32** (`Firebase_ESP_Client`). `Wire`, `WiFi`, FreeRTOS and ESP32 watchdog headers come with the ESP32 platform.
3. Open `sketch_nov30a.ino` in a folder named `sketch_nov30a`. Keep the configuration header in the same folder.
4. Copy `secrets.example.h` to `secrets.h` and fill in your own Wi-Fi SSID/password, Firebase Realtime Database URL and authorized database credential. Configure database access securely; do not make the database publicly writable. The current firmware uses legacy-token authentication.
5. Select the appropriate ESP32 board and serial port, compile and upload.
6. Open Serial Monitor at **115200 baud** to view sensor readings, fault flags, irrigation decisions and cloud upload messages.
7. Open Firebase Realtime Database and expand `fields/field_1` to inspect the latest and historical records. Allow time for the configured 15-minute record interval after the initial upload.

Exact tested board-package and library versions have not been supplied; record them when reproducing the build. This README documents the source but does not certify a successful new compilation.

## 8. Current G2 and planned G3

G2 evidence includes physical sensor acquisition, Firebase reception and preliminary communication benchmarking. A separate benchmark measured approximately 91.46 ms for local sensing/decision processing and 256.67 ms for a Firebase timestamp-write round trip (three runs). These are different operations, not ML inference or end-to-end dashboard latency measurements.

G3 plans: compare lightweight ML models for powdery mildew environmental risk, provide local warning alarms, validate irrigation rules and physical valve operation, develop farmer dashboard and historical analytics, and investigate 4G/LTE connectivity for farms without Wi-Fi. Automatic ventilation is future scope. The system does not detect cucurbitacin toxins directly; irrigation aims to reduce contributing drought stress.

## 9. Team contributions

| Member | Contribution |
| --- | --- |
| Ahmed Salah | Hardware assembly and sensor integration |
| Omar Tamer | Agricultural research, use-case definition and system architecture |
| Adam Mostafa | ESP32 firmware and sensor calibration |
| Ali Ayman | Prototype testing and Firebase integration |

The project extends the earlier AgriTwin sensing-node baseline with connected-system integration and control firmware.

## Security

Never commit `secrets.h`, real passwords or Firebase database secrets. Keep `secrets.h` in `.gitignore` and rotate any previously exposed credentials. If a secret was already committed, revoke it and remove it from repository history. Prefer scoped authentication and restrictive Firebase rules for production.
