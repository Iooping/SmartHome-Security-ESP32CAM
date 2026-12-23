# Smart Home Security System — ESP32-CAM + Reed Switch + PIR

A multi-sensor smart home security system built around the **ESP32-CAM**, combining door-state detection, motion sensing, and camera surveillance for reliable, automated home protection.

> 4th-year group project at Carlos Hilado Memorial State University (CHMSU) — finished and presented in January 2026.

## How it works

The ESP32-CAM is the central control unit — processing, Wi-Fi connectivity, and a built-in camera in one module.

### Inputs (3 sensors)

| Sensor | Role |
|---|---|
| **Reed switch** | Detects door state (open/closed) to automatically **arm or disarm** the system |
| **PIR motion sensor** | Detects motion/presence while the system is armed |
| **ESP32-CAM** | Monitors ambient light levels to improve detection accuracy in low-light/night conditions |

### Outputs (3 responses)

When the system is armed and motion is detected:

1. **Buzzer** — audible alarm
2. **Red LED** — visual intrusion indicator
3. **ESP32-CAM camera** — surveillance capture

## Objectives

- Design a microcontroller-based home security system using ESP32-CAM
- Detect unauthorized entry through door/window openings and indoor motion
- Trigger alarms (buzzer + LED) upon intrusion detection
- Automate arming/disarming based on door state, with manual control
- Support future expansion (GSM alerts, video recording)

## Demonstration flow

1. **Close the door** → reed switch contact arms the system automatically
2. **Wave a hand** in front of the PIR sensor while armed → ESP32-CAM processes the movement, alarm state triggers
3. **Intrusion phase** → buzzer sounds, red LED flashes, ESP32-CAM begins surveillance

## Tech

ESP32-CAM · Reed switch · PIR sensor · C++ (Arduino framework)

## Links

- Portfolio: https://cordova-portfolio.vercel.app
- LinkedIn: https://www.linkedin.com/in/joshua-cordova-445442247

*Source sketch and demo video available on request.*
