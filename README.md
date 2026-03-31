# Arduino-Ultrasonic-Distance-Meter-with-LCD-I2C-
Project Overview

This project demonstrates how to measure distance using an HC-SR04 ultrasonic sensor and display the result on a 16x2 LCD (I2C) using Arduino.

It is perfect for beginners learning:

Sensors
Arduino programming
LCD interfacing
🛠️ Components Required
Arduino Uno/Nano
Ultrasonic Sensor (HC-SR04)
16x2 LCD with I2C module
Jumper wires
🔌 Circuit Connections
Ultrasonic Sensor
Pin	Arduino
VCC	5V
GND	GND
TRIG	D2
ECHO	D3
LCD (I2C)
Pin	Arduino
VCC	5V
GND	GND
SDA	A4
SCL	A5
📚 Library Required

Install:

LiquidCrystal_I2C
⚙️ Working Principle

The ultrasonic sensor sends sound waves and measures the time taken to return.

Distance is calculated using:

Distance = (Time × Speed of Sound) / 2
💻 Code

Upload the code from:

code/ultrasonic_lcd.ino
🖥️ Output

The LCD will display:

Distance:
25.4 cm
⚠️ Troubleshooting
Check wiring connections
Try I2C address (0x27 or 0x3F)
Adjust LCD contrast
Keep object within range (2cm – 400cm)
🚀 Applications
Obstacle detection
Smart parking system
Water level monitoring
Robotics projects
👨‍💻 Author

Muhammad Nadeem Ijaz
MPhil IoT | STEM Nova
