IoT-Based Water Logging Detection System

Overview

Urban flooding is a major challenge caused by blocked drainage systems and poor maintenance. This project presents an IoT-Based Water Logging Detection System that continuously monitors drainage conditions and detects potential blockages in real time. The system uses sensors, an ESP32 microcontroller, and wireless communication to alert authorities when abnormal drainage conditions are detected.

The objective is to reduce manual inspection efforts, improve response time, and contribute to smarter urban flood management.

Features
Real-time drainage monitoring
Water presence detection using Float Sensor
Flow rate monitoring using Flow Sensor
Automatic blockage detection
Instant alert notifications via Telegram/SMS
LCD display for local status monitoring
GPS-based location reporting
IoT cloud integration using ThingSpeak
Low-cost and scalable solution for smart cities

Hardware Components
Component	Purpose
ESP32	Main microcontroller
Flow Sensor	Measures water flow rate
Float Sensor	Detects water presence
LCD Display (16x2)	Displays system status
GSM Module 	Sends SMS alerts
Power Supply	Powers the system

Components used in the project include ESP32, LCD, GSM, GPS, Flow Sensor, and Float Sensor.

Working Principle
The Float Sensor checks whether water is present in the drainage channel.
The Flow Sensor continuously measures water movement.
The ESP32 analyzes sensor data.
If water is present but flow is below the threshold, the system identifies a possible blockage.
An alert is generated and sent to the concerned authority.
The current status is displayed on the LCD.
Data can be uploaded to ThingSpeak for remote monitoring.

System Flow
Water Present?
      |
      v
   Yes
      |
      v
Check Flow Rate
      |
      +------------------+
      |                  |
Flow Normal         Flow = 0 / Low
      |                  |
      v                  v
Normal Status      Blockage Detected
Display Status     Send Alert
      |                  |
      v                  v
 ThingSpeak Upload  SMS/Telegram Alert

Alert Mechanism

When the system detects:

Water present in drainage
Flow rate below threshold

It automatically sends an alert containing:

Blockage warning
Current flow rate
Location coordinates
Google Maps link for quick access
IoT Integration

The project supports:

Wi-Fi connectivity through ESP32
Cloud data logging using ThingSpeak
Remote monitoring dashboard
Real-time status updates

Future Improvements
Solar-powered deployment
Municipal IoT dashboard integration
LoRaWAN/NB-IoT communication
Multiple sensor node deployment
Mobile application support

Applications
Urban Drainage Monitoring
Flood Prevention Systems
Municipal Maintenance
Disaster Management

Results

Testing demonstrated successful detection of drainage blockages. When water was present but flow stopped, the system identified the blockage, displayed the warning on the LCD, and generated an alert notification. The use of affordable and readily available components makes the solution practical for large-scale deployment.

Author

Harsha Vardhan nalluri

⭐ If you found this project useful, consider giving this repository a star!