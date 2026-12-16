
# ESP8266 4-Channel WiFi Home Automation
Project Video link 👇👇
https://youtu.be/oUR77-eLeG4?si=qMorycRCUPXQlr4_
A simple WiFi-based Home Automation System using ESP8266. This project allows users to control four GPIO outputs through a local web server using a web browser.

Developed for DIY Electronics, IoT Automation, and Smart Home Projects.

## Project Overview

This project uses an ESP8266 development board to create a WiFi-connected home automation system.

After connecting to a WiFi network, the ESP8266 starts a web server. Users can access the server through its local IP address and control four output channels using ON/OFF buttons.

## Features

- 4-Channel GPIO Control
- WiFi Connectivity
- Local Web Server
- Browser-Based Control
- Real-Time Output State Display
- Simple HTML and CSS Interface
- Serial Monitor IP Address Display

## Hardware Requirements

| Component | Quantity |
|---|---:|
| ESP8266 NodeMCU | 1 |
| 4-Channel Relay Module | 1 |
| Jumper Wires | As Required |
| WiFi Router | 1 |

## GPIO Pin Configuration

| Channel | ESP8266 Pin | GPIO |
|---|---|---|
| Output 1 | D2 | GPIO4 |
| Output 2 | D5 | GPIO14 |
| Output 3 | D6 | GPIO12 |
| Output 4 | D1 | GPIO5 |

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- ESP8266WiFi Library

## WiFi Configuration

Update these lines in the source code with your WiFi credentials:

```cpp
const char* ssid = "SmartHome";
const char* password = "12345678";
```

## Installation & Setup

1. Install Arduino IDE.
2. Install the ESP8266 board package.
3. Connect your ESP8266 to your computer.
4. Open the project `.ino` file.
5. Select the correct ESP8266 board and COM port.
6. Upload the code.
7. Connect your ESP8266 to the configured WiFi network.
8. Open the Serial Monitor at 115200 baud.
9. Copy the displayed IP address.
10. Open the IP address in your browser.

## How It Works

The ESP8266 connects to an existing WiFi network and starts a web server on port 80.

The web interface provides ON/OFF controls for four GPIO outputs.

Each button sends an HTTP GET request to the ESP8266, which updates the corresponding GPIO output.

## Project Information

**Project:** 4-Channel WiFi Home Automation

**Platform:** ESP8266 NodeMCU

**Communication:** WiFi

**Web Server:** Local HTTP Server

**Programming Language:** C++

**Developer:** Technical BD

## Safety Notes

- Verify relay module voltage and wiring before use.
- Do not connect mains voltage directly to ESP8266 GPIO pins.
- Use properly rated relay modules and insulated enclosures.
- The original code uses HIGH/LOW output logic. Active-LOW relay modules may require inverted logic.

## Future Improvements

- Modern Responsive Dashboard
- Mobile-Friendly Interface
- Relay State Persistence
- Access Authentication
- Improved Network Handling

## Author

**Technical BD**

YouTube: https://youtube.com/@technicalbdvrj

DIY Electronics | IoT | ESP32 | ESP8266 | Robotics

---

If you like this project, consider giving the repository a Star!
