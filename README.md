# Smart Electricity Energy Meter (ESP32 + Blynk)

IoT-based real-time energy monitoring system built for EE 203 – Embedded Systems
(Prof. Santosh Biswas, IIT Bhilai). Measures AC voltage and current, computes power
and cumulative energy, and streams data to the Blynk mobile app.

## Overview
Traditional meters require manual reading. This project automates that with IoT:
ESP32 samples voltage/current, computes power (W) and energy (kWh), and pushes
live data to a phone dashboard for remote monitoring.

## Hardware
- ESP32 WiFi Module
- ZMPT101B AC Voltage Sensor
- SCT-013-030 Non-invasive AC Current Sensor (up to 100A)
- 16x2 LCD Display
- 10kΩ resistors x2, 100Ω resistor, 10µF capacitor
- Breadboard + jumper wires

## Circuit Diagram
![Circuit Diagram](images/circuit_diagram.png)

## How It Works
1. ZMPT101B conditions 220V AC mains into a safe analog signal.
2. SCT-013 clamp sensor non-invasively measures live-wire current.
3. ESP32 ADC reads both signals; EmonLib computes RMS voltage, RMS current,
   and apparent power.
4. Energy (kWh) is integrated over time.
5. Results shown on LCD and pushed to Blynk over WiFi.

## Getting Started
1. Install libraries: EmonLib, Blynk, LiquidCrystal, WiFi.
2. Set your Blynk auth token, WiFi SSID/password in energy_meter.ino.
3. Calibrate `vCalibration` and `currCalibration` against a reference meter.
4. Flash to ESP32 — connect ESP32 GPIOs only through the sensors, never
   directly to mains.

⚠️ Safety: involves 220V AC. Ensure proper isolation/insulation.

## Results
Live voltage, current, power, and cumulative energy shown on LCD and
Blynk dashboard with remote access.

## Team
B. Vivek Vardhan (12240390) · B. Sai Sampath (12240380) ·
B. Battu Chaitanya (12240370) · M. Harshith (12241030)
Course: EE 203, Embedded Systems — IIT Bhilai

## Future Improvements
- Overload alerts via Blynk notifications
- Historical usage logging
- Relay-based remote load cutoff