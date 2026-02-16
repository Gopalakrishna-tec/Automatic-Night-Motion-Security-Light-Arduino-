# Automatic Night Motion Security Light (Arduino)

A microcontroller‑based intelligent lighting system that activates illumination only when motion is detected under low‑light conditions. The design integrates ambient light sensing (LDR) with passive infrared (PIR) motion detection to deliver an energy‑efficient and practical security solution suitable for indoor and outdoor environments.

---

## 📖 Overview

This project demonstrates embedded decision‑making using both analog and digital sensors. The controller continuously evaluates ambient brightness and human activity before enabling the lighting output. By preventing unnecessary operation during daytime, the system significantly reduces power consumption while improving safety and convenience.

---

## ✨ Key Features

* Automatic day/night detection
* Motion‑triggered lighting control
* Power‑efficient operation
* Real‑time serial monitoring
* Simple, low‑cost hardware design
* Easily expandable to relay or IoT systems

---

## 🧠 System Operation

1. The LDR measures environmental light intensity.
2. When brightness exceeds threshold → system disabled (Day Mode).
3. When darkness detected → motion monitoring enabled (Night Mode).
4. PIR detects infrared variation caused by human movement.
5. Light output activates for a fixed duration.
6. Output turns OFF automatically when motion stops.

---

## 🔧 Hardware Components

| Component                 | Quantity    |
| ------------------------- | ----------- |
| Arduino UNO / Nano        | 1           |
| PIR Sensor (HC‑SR501)     | 1           |
| LDR                       | 1           |
| 10kΩ Resistor             | 1           |
| LED / Relay Module        | 1           |
| 220Ω Resistor             | 1           |
| Breadboard & Jumper wires | As required |

---

## 🔌 Wiring Details

### PIR Sensor

| Pin | Connection |
| --- | ---------- |
| VCC | 5V         |
| GND | GND        |
| OUT | D2         |

### LDR Voltage Divider

| Node         | Connection         |
| ------------ | ------------------ |
| LDR Leg 1    | 5V                 |
| LDR Leg 2    | A0 + 10kΩ resistor |
| Resistor End | GND                |

### Output LED

| Pin     | Connection  |
| ------- | ----------- |
| Anode   | D7 via 220Ω |
| Cathode | GND         |

---

## ▶️ Execution Steps

1. Assemble hardware as per wiring table
2. Upload Arduino firmware (.ino file)
3. Open Serial Monitor at 9600 baud
4. Adjust threshold value according to room lighting
5. Test under dark conditions with motion

---

## 🖥 Sample Serial Output

```
LDR = 780 NIGHT Motion Detected → LED ON
LDR = 760 NIGHT No motion → LED OFF
LDR = 120 DAY — Light Disabled
```

---

## 🏗 Applications

* Smart street lighting
* Home automation systems
* Corridor and staircase lighting
* Parking security systems
* Hospital wards and campuses

---

## 📈 Learning Objectives

* Analog vs Digital sensor interfacing
* Embedded logic implementation
* Power‑aware system design
* Practical automation development

---

## 🔮 Future Improvements

* Replace LED with AC relay control
* Add buzzer alarm notification
* Integrate GSM / IoT monitoring
* Adjustable timer and sensitivity control


This project is released for educational and academic use. Feel free to modify and enhance.
