# Servo-Motor-Control-Using-Ultrasonic-Sensor-HC-SR04

## Project Description

This project controls a Servo Motor using an HC-SR04 Ultrasonic Sensor and an Arduino Uno. The ultrasonic sensor continuously measures the distance to nearby objects.

- If an object is detected at a distance of **10 cm or less**, the servo motor rotates to **90°**, and an LED turns on.
- If the object moves farther than **10 cm**, the servo motor returns to **0°**, and the LED turns off.

---

## Components

- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- SG90 Servo Motor
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires
- USB Cable

---

## Circuit Connections

### Ultrasonic Sensor (HC-SR04)

| HC-SR04 Pin | Arduino Pin |
|--------------|-------------|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

### Servo Motor

| Servo Wire | Arduino Pin |
|-------------|-------------|
| Signal (Orange/Yellow) | D6 |
| VCC (Red) | 5V |
| GND (Brown/Black) | GND |

### LED

| LED Pin | Arduino Pin |
|----------|-------------|
| Anode (+) | D7 through 220Ω resistor |
| Cathode (-) | GND |

---

## How It Works

1. The ultrasonic sensor measures the distance continuously.
2. If the measured distance is **10 cm or less**:
   - The servo motor rotates to **90°**.
   - The LED turns on.
3. If the distance is greater than **10 cm**:
   - The servo motor returns to **0°**.
   - The LED turns off.

---

## Software

- Arduino IDE

---

## Programming Language

- Arduino C++
