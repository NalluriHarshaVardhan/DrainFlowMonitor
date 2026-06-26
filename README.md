# 🌊 Smart DrainGuard: IoT-Based Water Logging Detection System

<div align="center">

### *An intelligent IoT solution for real-time urban drainage monitoring and early flood prevention.*

![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-ESP32-blue)
![IoT](https://img.shields.io/badge/IoT-Smart%20City-orange)
![Arduino](https://img.shields.io/badge/Built%20With-Arduino-00979D)

</div>

---

# 📖 About The Project

Urban flooding is one of the major challenges faced by modern cities. Blocked drainage systems often remain unnoticed until severe waterlogging occurs, resulting in traffic congestion, property damage, and public inconvenience.

**Smart DrainGuard** is an IoT-powered drainage monitoring system that continuously monitors water presence and water flow inside drainage channels. By combining a **Float Sensor**, **Flow Sensor**, **ESP32**, **GPS**, **Telegram Alerts**, and **ThingSpeak Cloud Monitoring**, the system can detect drainage blockages in real time.

Whenever water is present but the flow rate becomes negligible, the ESP32 identifies a possible blockage and immediately sends an alert along with the location information, enabling rapid maintenance and minimizing flooding risks.

This project demonstrates how affordable IoT technologies can contribute to building **smarter, safer, and flood-resilient cities**.

---

# ✨ Key Features

* ✅ Real-Time Water Logging Detection
* ✅ Continuous Drainage Flow Monitoring
* ✅ Automatic Blockage Identification
* ✅ Instant Telegram Alerts
* ✅ GPS-Based Location Reporting
* ✅ 16×2 LCD Live Status Display
* ✅ ThingSpeak Cloud Monitoring
* ✅ Wi-Fi Enabled Remote Monitoring
* ✅ Cost-Effective Smart City Solution

---

# 🛠 Hardware Used

| Component           | Description                                 |
| ------------------- | ------------------------------------------- |
| ESP32               | Main Controller                             |
| Float Sensor        | Detects Water Presence                      |
| Flow Sensor         | Measures Water Flow                         |
| GPS Module (NEO-6M) | Provides Location Information               |
| 16×2 LCD            | Displays System Status                      |
| Wi-Fi               | Enables Telegram & ThingSpeak Communication |
| Power Supply        | Powers the System                           |

---

# 🔌 ESP32 Pin Connections

| Component             | ESP32 Pin         | Description                |
| --------------------- | ----------------- | -------------------------- |
| Float Sensor (Signal) | GPIO 23           | Detects water presence     |
| Flow Sensor (Signal)  | GPIO 19           | Measures water flow rate   |
| LCD RS                | GPIO 5            | Register Select            |
| LCD EN                | GPIO 17           | Enable                     |
| LCD D4                | GPIO 16           | LCD Data Bit 4             |
| LCD D5                | GPIO 4            | LCD Data Bit 5             |
| LCD D6                | GPIO 2            | LCD Data Bit 6             |
| LCD D7                | GPIO 15           | LCD Data Bit 7             |
| LCD VSS               | GND               | Ground                     |
| LCD VDD               | 5V                | Power Supply               |
| LCD RW                | GND               | Write Mode                 |
| LCD V0                | 10k Potentiometer | LCD Contrast Control       |
| LCD A                 | 5V                | LCD Backlight (+)          |
| LCD K                 | GND               | LCD Backlight (-)          |
| Flow Sensor VCC       | 5V                | Power Supply               |
| Flow Sensor GND       | GND               | Ground                     |
| Float Sensor VCC*     | 3.3V / 5V*        | Power Supply (if required) |
| Float Sensor GND*     | GND               | Ground (if required)       |

> **Note:** Depending on the float sensor model, it may have either two wires (Signal and GND) or three wires (VCC, GND, and Signal).

---

# 🔧 Circuit Diagram

![Circuit Diagram](CircuitDiagram.png)

---

# ⚙️ Working Principle

```text
Water Enters Drain
        │
        ▼
Float Sensor Detects Water
        │
        ▼
Flow Sensor Measures Flow Rate
        │
        ▼
Is Water Present?
        │
       YES
        │
        ▼
Is Flow Rate Below Threshold?
        │
   ┌────┴────┐
   │         │
  NO        YES
   │         │
   ▼         ▼
Normal    Blockage
Status    Detected
   │         │
   ▼         ▼
Upload    Send Telegram
Data      Alert + GPS
```

---

# 🚨 Alert System

When a blockage is detected, the system automatically sends a Telegram notification containing:

* 🚨 Blockage Alert
* 📍 GPS Coordinates
* 🗺 Google Maps Location Link
* 🌊 Water Flow Rate
* ⏰ Detection Time

---

# ☁️ Cloud Monitoring

The system uploads sensor data to **ThingSpeak**, enabling:

* Live Monitoring
* Historical Data Analysis
* Performance Tracking
* Smart City Dashboard Integration

---

# 🧪 Results

The prototype was successfully tested under multiple operating conditions.

### Successfully Detected

* ✅ No Water Condition
* ✅ Normal Water Flow
* ✅ Water Presence
* ✅ Drainage Blockage
* ✅ Telegram Alert Generation
* ✅ GPS Location Transmission
* ✅ ThingSpeak Data Upload

---

# 🚀 Installation

1. Clone this repository.

```bash
git clone https://github.com/NalluriHarshaVardhan/DrainFlowMonitor.git
```

2. Open `DrainFlowMonitor_Code` (or your `.ino` file) in Arduino IDE.

3. Install the **ESP32 Board Package**.

4. Install the required libraries:

   * WiFi.h
   * HTTPClient.h
   * LiquidCrystal.h

5. Configure:

   * Wi-Fi SSID & Password
   * Telegram Bot Token
   * Chat ID
   * ThingSpeak API Key

6. Upload the code to the ESP32.

---

# 📂 Project Structure

```text
DrainFlowMonitor/
│
├── docs/
│   ├── Project_Documentation.pdf
│   ├── Project_Report.pdf
│  
├── DrainFlowMonitor_Code
├── README.md
└── .gitignore
```

---

# 📚 Documentation

Detailed project documents are available in the **docs/** folder.

| Document                     | Description                                                                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 📘 Project_Documentation.pdf | Visual guide containing components, circuit diagrams, ESP32 pin connections, hardware setup, Telegram alerts, ThingSpeak dashboard, flowcharts, and project results. |
| 📄 Project_Report.pdf        | Detailed technical report covering objectives, methodology, implementation, testing, conclusion, and future scope.                                                   |                                                                                      |

---

# 🔮 Future Enhancements

* ☀️ Solar-Powered Operation
* 📱 Mobile Application
* 📡 LoRaWAN Integration
* 🏙 Municipal Smart Dashboard
* 🌐 Multi-Node Smart Drainage Network

---

---


# ⭐ Support

If you found this project useful, please consider:

* ⭐ Starring this repository
* 🍴 Forking the project
* 🛠️ Contributing improvements
* 📢 Sharing it with others

---

<div align="center">

### ⭐ If you like this project, don't forget to give it a star!


</div>
