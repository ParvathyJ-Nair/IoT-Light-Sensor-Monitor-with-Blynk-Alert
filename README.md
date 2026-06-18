# IoT-Light-Sensor-Monitor-with-Blynk-Alert
An ESP8266-based IoT project that monitors ambient light levels using an LDR (Light Dependent Resistor) and sends real-time data and alerts to the Blynk mobile app. When light intensity crosses a defined threshold, a virtual LED alert is triggered on the dashboard.


## 📋 Table of Contents

- [Features](#features)
- [Hardware Requirements](#hardware-requirements)
- [Circuit Diagram](#circuit-diagram)
- [Software Requirements](#software-requirements)
- [Blynk Dashboard Setup](#blynk-dashboard-setup)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Security Notice](#security-notice)
- [License](#license)

---

## ✨ Features

- 📡 Real-time LDR data streamed to Blynk every 10 seconds
- 💡 Virtual LED alert triggered when light exceeds threshold
- 📊 Live gauge/graph visualization on Blynk dashboard
- 🌐 Wi-Fi connected via ESP8266 (NodeMCU / Wemos D1)
- ⚙️ Easy-to-configure threshold value

---

## 🔧 Hardware Requirements

| Component | Quantity |
|---|---|
| ESP8266 (NodeMCU / Wemos D1 Mini) | 1 |
| LDR (Light Dependent Resistor) | 1 |
| 10kΩ Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | As needed |
| Micro USB Cable | 1 |

---

## 🔌 Circuit Diagram

```
3.3V ──────┬──────────────────────────────
           │
          LDR
           │
           ├──────────────────────── A0 (ESP8266)
           │
         10kΩ
           │
GND ───────┴──────────────────────────────
```

Connect the LDR and a 10kΩ pull-down resistor in a voltage divider configuration. The midpoint connects to the **A0** analog pin of the ESP8266.

---

## 💻 Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software) (v1.8+ or v2.x)
- **ESP8266 Board Package** — Add this URL in Arduino IDE Preferences:
  ```
  http://arduino.esp8266.com/stable/package_esp8266com_index.json
  ```
- **Blynk Library** — Install via Arduino Library Manager:
  - `Blynk` by Volodymyr Shymanskyy

---

## 📱 Blynk Dashboard Setup

1. Create a new **Template** in [Blynk Cloud](https://blynk.cloud)
2. Add the following **Datastreams**:

   | Virtual Pin | Type | Name | Range |
   |---|---|---|---|
   | V0 | Integer | LDR Value | 0 – 1023 |
   | V1 | Integer | Alert LED | 0 – 255 |

3. Add **Widgets** to your dashboard:
   - **Gauge** or **Chart** → linked to `V0` (to display LDR readings)
   - **LED** widget → linked to `V1` (to show the light alert)

---

## ⚙️ Configuration

Before uploading, update the following in `led_alert_ldr_blynk.ino`:

```cpp
// Blynk credentials
#define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "YOUR_TEMPLATE_NAME"
#define BLYNK_AUTH_TOKEN    "YOUR_AUTH_TOKEN"

// Wi-Fi credentials
char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";

// Light threshold (0–1023)
#define LDR_LIMIT 40
```

> Adjust `LDR_LIMIT` to match your environment. Higher values mean the alert triggers only in brighter conditions.

---

## ⚡ How It Works

1. The ESP8266 connects to Wi-Fi and authenticates with Blynk on startup.
2. A timer fires every **10 seconds**, calling `sendLDR()`.
3. `sendLDR()` reads the analog value from the LDR on pin **A0** (range: 0–1023).
4. The raw value is sent to **V0** for live monitoring on the dashboard.
5. If the value exceeds `LDR_LIMIT`, **V1** is set to `255` (LED ON); otherwise `0` (LED OFF).

---

## 🚀 Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/iot-light-sensor-blynk.git
   ```
2. Open `led_alert_ldr_blynk.ino` in Arduino IDE.
3. Fill in your credentials as described in [Configuration](#configuration).
4. Select your board: **Tools → Board → NodeMCU 1.0 (ESP-12E Module)**
5. Select the correct COM port and click **Upload**.
6. Open the **Serial Monitor** at `115200` baud to view live LDR readings.
7. Open the **Blynk app** to see real-time data and alerts.

---

## 🔒 Security Notice

> ⚠️ **Never commit real credentials to a public repository.**

Before pushing to GitHub, replace sensitive values with placeholders:

```cpp
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"
char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";
```

Consider using a `secrets.h` file and adding it to `.gitignore` for safer credential management.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

> Built with ❤️ using ESP8266 + Blynk IoT Platform
