# Door Alarm System

A low-budget door alarm built from parts I already had. One ESP32 sits on the door, detects movement with an ultrasonic sensor and sounds a buzzer. A second ESP32 hosts a web dashboard, so you can check whether the alarm has been triggered when you're away from the door.

## How it works
1. The door unit measures distance with the HC-SR04.
2. If the reading goes above 5 cm, the buzzer sounds.
3. The door unit sends its status to the server as JSON over Bluetooth.
4. The server shows the status on a web page over Wi-Fi.

## Components
- 2x ESP32 development boards
- 1x HC-SR04 ultrasonic sensor
- 1x passive buzzer
- 1x 330Ω and 2x 1000Ω resistors
- Breadboard and jumper wires

## Wiring
![Wiring diagram](docs/images/wire-diagram.JPG)

The pins in the diagram differ from the code. The code uses:

| Part | GPIO |
|---|---|
| HC-SR04 echo | 26 |
| HC-SR04 trigger | 27 |
| Buzzer | 25 |

The HC-SR04 runs on 5V, but the ESP32's pins use 3.3V logic, so connecting the echo pin directly could damage the board. I used a potential divider to bring the signal down to a safe level.

## Setup
Private details aren't included in this repo, so create these files before building.

`Web-Server/include/hidden.h`
```cpp
#pragma once
const char* ssid = "your-network";
const char* password = "your-password";
```

`Door-Alarm/include/hidden.h`
```cpp
#pragma once
#include <Arduino.h>
extern uint8_t serverAddress[6];
```

`Door-Alarm/src/hidden.cpp`
```cpp
#include "hidden.h"
// Bluetooth MAC address of the web server ESP32
uint8_t serverAddress[6] = {0x00, 0x00, 0x00, 0x00, 0x00, 0x00};
```
> **Status:** prototype, no longer in development. The Bluetooth link between the two boards is unfinished.
