# Door Alarm System

A low-budget door alarm built from parts I already had. One ESP32 sits on the door, detects movement with an ultrasonic sensor and sounds a buzzer. A second ESP32 hosts a web dashboard, so you can check whether the alarm has been triggered when you're away from the door.

The HC-SR04 runs on 5V, but the ESP32's pins use 3.3V logic, so connecting the echo pin directly could damage the board. I used a potential divider to bring the echo signal down to a safe level.

## Components used:
- 2x ESP32 Development Board
- 1x HC-SR04 (Ultrasonic Sensor)
- 1x Passive Buzzer
- 3x Resistors
    - 1x 330Ω Resistor
    - 2x 1000Ω Resistor
- Breadboard jumper wires
- Breadboard

## Features
- ESP32 Bluetooth Communication
- HC-SR04 Ultrasonic distance detection
- Web-based monitoring dashboard
- JSON-based system for status updates
- Real-time status updates

## Wire Diagram
![Wire Diagram](docs/images/wire-diagram.JPG)

## Wire Diagram Explaination

### * PLEASE NOTE, THE PINS ON THE DIAGRAM ARE DIFFERNT THAN THE SCRIPTS. CHANGE THE PIN DEFINTIONS IN THE SCRIPTS ACCORDINGLY *

The HC-SR04 (Ultrasonic Sensor) requires 5v to function, fortunately the ESP32 board 
has a 5v output. Issue is the ESP32 works on 3.3v logic, meaning when trying to send 
5v back to the ESP32 (via the echo pin) the board can't understand it. I worked around 
this issue by creating a potential divder circuit, so the voltage is dropped from 5v 
to 3.3v.

The rest of the diagram is pretty self explaintory, should be able to replicate with
yourself by following the diagram.

## Missing folders

### Web Server
A library that is mentioned under 'main.cpp' but not stored in this repository is 
'hidden.h'. This file contains the SSID and Password for your network, obviously for 
secruity reasons I kept this file from my reposistory. It is important though that you 
replicate this folder in your own clones.

### Door Alarm
Also same for Door Alarm section, another 'hidden.h' and 'hidden.cpp' files contains the
mac address for the web-server ESP32 which is used in the 'bluetooth.cpp' folder. Once 
again when cloning this repository ensure you replicate these files.
