# 🚗 Accident Detection System

An Arduino Mega 2560 based intelligent accident detection system that detects vehicle collisions using an ADXL345 accelerometer and automatically sends the accident location via SMS using a SIM800L GSM module.

> **Status:** ✅ Completed

---

## 📸 Prototype

<p align="center">
  <img src="images/prototype.jpg" width="700" alt="Prototype">
</p>

---

## 📖 Overview

Every minute counts after a road accident. This project automatically detects a possible collision, gives the driver a **5-second window** to cancel a false alarm, and if no response is received, sends an emergency SMS containing the GPS location to a predefined contact.

The system is designed to reduce emergency response time while minimizing false alerts.

---

## ✨ Features

* 🚗 Automatic accident detection
* 📍 GPS location tracking
* 📩 SMS notification using SIM800L
* ⏳ 5-second false alarm countdown
* 🔔 Audible buzzer warning
* 🛑 Manual alert cancellation
* 🔋 Battery-powered operation
* ⚙️ Adjustable acceleration threshold

---

## 🛠 Hardware Used

| Component       | Model             |
| --------------- | ----------------- |
| Microcontroller | Arduino Mega 2560 |
| Accelerometer   | ADXL345           |
| GPS Module      | u-blox NEO-6M     |
| GSM Module      | SIM800L           |
| Buzzer          | Active Buzzer     |
| Cancel Button   | Push Button       |
| Power Source    | Battery           |

---

## 🏗 System Block Diagram

<p align="center">
  <img src="images/block_diagram.png" width="800" alt="Block Diagram">
</p>

---

## 🔄 System Workflow

```text
Vehicle Impact
      │
      ▼
 ADXL345 Detects Shock
      │
      ▼
 Arduino Mega Processes Data
      │
      ▼
 Trigger Threshold Reached?
      │
      ├── No → Continue Monitoring
      │
      └── Yes
              │
              ▼
        Activate Buzzer
              │
              ▼
     Start 5-second Countdown
              │
     ┌────────┴─────────┐
     │                  │
 Cancel Button      No Response
   Pressed               │
     │                   ▼
 Stop Alert      Read GPS Coordinates
                         │
                         ▼
                  Send SMS via GSM
```

---

## ⚙️ Working Principle

1. The ADXL345 continuously monitors acceleration.
2. If the measured acceleration exceeds a predefined threshold, a possible accident is detected.
3. A buzzer sounds and a 5-second countdown begins.
4. The user can cancel the alert using the push button.
5. If the countdown expires, the Arduino retrieves the current GPS coordinates.
6. The SIM800L sends an emergency SMS containing the accident location.

---

## 📱 Sample Emergency SMS

```text
Emergency Alert!

A possible vehicle accident has been detected.

Location:
Latitude : XX.XXXXXX
Longitude: YY.YYYYYY

Please respond immediately.
```

---

## 📊 System Specifications

| Parameter        | Value             |
| ---------------- | ----------------- |
| Controller       | Arduino Mega 2560 |
| Detection Sensor | ADXL345           |
| Positioning      | NEO-6M GPS        |
| Communication    | SIM800L GSM       |
| Alert Delay      | 5 Seconds         |
| Notification     | SMS               |
| Power Supply     | Battery           |

---

## 📂 Repository Structure

```text
Accident-Detection-System/
│
├── firmware/
│   ├── Accident_Detection.ino
│   ├── gps/
│   ├── gsm/
│   └── sensors/
│
├── hardware/
│   ├── schematic.pdf
│   ├── wiring_diagram.png
│   └── datasheets/
│
├── images/
│   ├── prototype.jpg
│   ├── block_diagram.png
│   ├── circuit.jpg
│   └── testing.jpg
│
├── docs/
│   ├── Project_Report.pdf
│   └── Presentation.pptx
│
├── videos/
│   └── demo.mp4
│
├── LICENSE
└── README.md
```

---

## 📸 Project Gallery

### Prototype

<p align="center">
  <img src="images/prototype.jpg" width="700">
</p>

### Circuit

<p align="center">
  <img src="images/circuit.jpg" width="700">
</p>

### Testing

<p align="center">
  <img src="images/testing.jpg" width="700">
</p>

---

## 🚀 Future Improvements

* 📱 Mobile application integration
* ☁️ Cloud-based accident logging
* 📞 Automatic emergency calling
* 🌐 IoT dashboard for live monitoring
* 🧭 Vehicle speed estimation
* 🛰 Real-time location tracking
* 🤖 Machine learning-based accident classification

---

## 📚 Libraries Used

* TinyGPS++
* Adafruit ADXL345 Library
* SoftwareSerial
* Wire

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

---

## 👨‍💻 Author

**Meheraz Rifat**

B.Sc. in Electrical and Electronic Engineering (EEE)

University of Chittagong

---

## 📄 License

This project is licensed under the MIT License.
