# Dual-Entrance Smart Parking System 🚗

An embedded smart parking system built using **8051 and ESP32**, featuring 9-slot parking management, dual-entrance recommendations and a real-time Wi-Fi dashboard.

## Overview

The 8051 monitors parking slots, manages occupancy and calculates the nearest available slot for two entrances. An ESP32 receives the data through UART and displays live parking information on a Wi-Fi dashboard.

## Key Features

- 9-slot parking occupancy monitoring using push buttons.
- Dual-entrance parking recommendations.
- Entrance 1 searches Slot 1 → Slot 9.
- Entrance 2 searches Slot 9 → Slot 1.
- 16×2 LCD for parking recommendations.
- UART communication between 8051 and ESP32.
- ESP32-hosted Wi-Fi dashboard for real-time monitoring.

## System Architecture

```text
9 Push Buttons
      |
      v
  8051 MCU
      |
      +------> 16×2 LCD
      |
      | UART
      v
    ESP32
      |
      | Wi-Fi
      v
 Web Dashboard
```

## Hardware & Technologies

| Hardware | Technologies |
|---|---|
| AT89C5131A-M 8051 | 8051 Assembly |
| ESP32-WROOM-32 | Arduino IDE |
| 16×2 LCD | UART Communication |
| 9 Push Buttons | HTML, CSS, JavaScript |

## Dual-Entrance Recommendation Logic

| Entrance | Search Direction |
|---|---|
| Entrance 1 | Slot 1 → Slot 9 |
| Entrance 2 | Slot 9 → Slot 1 |

**Example:** If Slots 1, 2, 8 and 9 are occupied:

- Entrance 1 → Slot 3
- Entrance 2 → Slot 7

## Wi-Fi Dashboard

- **SSID:** SmartParking
- **Password:** parking123
- **URL:** http://192.168.4.1

## Repository Structure

```text
├── 8051/
│   └── smart_parking_8051.asm
├── ESP32/
│   └── smart_parking_esp32.ino
└── README.md
```

## Future Improvements

- Automatic vehicle detection using IR/ultrasonic sensors.
- Parking history and occupancy analytics.
- Persistent parking-status storage.

**Note:** Push buttons currently simulate vehicle occupancy. Parking states reset to FREE after an 8051 reset.

**Project Domain:** Embedded Systems | Microcontrollers | IoT
