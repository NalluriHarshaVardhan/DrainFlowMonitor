 Smart DrainGuard: IoT-Based Water Logging Detection System

<div align="center">


*An intelligent IoT solution for real-time urban drainage monitoring and early flood prevention.*

</div>

---

About The Project

Urban flooding is one of the most common problems faced by modern cities. Blocked drainage systems often remain unnoticed until severe waterlogging occurs, causing traffic disruptions, property damage, and public inconvenience.

**Smart DrainGuard** is an IoT-powered drainage monitoring system that continuously tracks water presence and flow conditions inside drainage channels. When water is present but flow stops, the system immediately detects a possible blockage and sends alerts to authorities for rapid action.

This project demonstrates how low-cost IoT devices can help build **smarter, safer, and flood-resilient cities**. 

---

Key Features

✅ Real-Time Water Logging Detection

✅ Continuous Drainage Flow Monitoring

✅ Automatic Blockage Identification

✅ Instant Telegram/SMS Alerts

✅ GPS-Based Location Reporting

✅ LCD Status Display

✅ Cloud Data Logging via ThingSpeak

✅ Wi-Fi Enabled Remote Monitoring

✅ Cost-Effective Smart City Solution

---
 Hardware Used

| Component    | Description                   |
| ------------ | ----------------------------- |
| ESP32        | Main Controller               |
| Float Sensor | Detects Water Presence        |
| Flow Sensor  | Measures Water Flow           |
| LCD 16x2     | Displays Live Status          |
| GSM Module   | Sends Alert Messages          |
| GPS Module   | Provides Location Coordinates |
| Power Supply | Powers the System             |



---
 How It Works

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
Is Flow Rate Low?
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
Upload    Send Alert
Data      Notification
```

---

Alert System

Whenever the system detects:

* Water present in the drain
* Flow rate below threshold

It automatically sends:

 Blockage Alert

 Location Coordinates

 Google Maps Link

 Flow Rate Information


---

 IoT Dashboard

The system uploads live data to **ThingSpeak**, allowing:

* Remote Monitoring
* Historical Data Analysis
* Smart City Dashboard Integration
* Performance Tracking

---

Project Prototype

### Hardware Setup

* ESP32 Controller
* Flow Sensor Assembly
* Float Sensor Unit
* LCD Display
* GSM Communication Module
* GPS Tracking Module

Built on a compact prototype platform for testing and demonstration purposes. 

---

# Results

### Successful Detection of:

Normal Water Flow

Water Presence

Drainage Blockage Conditions

Real-Time Alert Generation

Cloud Data Upload


---

# Future Enhancements

* Solar-Powered Operation
* Mobile Application
* LoRaWAN Integration
* Municipal Dashboard Connectivity
* Multi-Node Smart Drainage Network



---

#  Developed By

### Harsha Vardhan Nalluri


---

## ⭐ Support

If you found this project useful, please consider:

