# Wireless EV Charging Station with RFID-Based Authentication and Real-Time Energy Metering

## Overview
This project presents a smart wireless EV charging prototype that combines Wireless Power Transfer (WPT), RFID-based authentication, and real-time energy metering using ESP32 and Arduino. The system enables secure and contactless charging by allowing only authenticated users to access the charging station.

The project demonstrates the practical implementation of inductive wireless charging integrated with embedded control, live monitoring, and user authentication mechanisms.

---

## Features
- Wireless power transfer using inductive coupling
- RFID-based secure authentication
- Real-time voltage and current monitoring
- Energy metering and live parameter display
- Relay-controlled charging mechanism
- LCD display for charging status
- ESP32 and Arduino-based embedded system
- Contactless EV charging prototype

---

## Hardware Components
- ESP32
- Arduino Uno
- MFRC522 RFID Module
- RFID Tags/Cards
- Relay Module
- LCD Display (16x2 I2C)
- Transmitter Coil
- Receiver Coil
- INA2119 current and voltage sensor
- Capacitors and Resistors
- Power Supply

---

## Software Used
- Arduino IDE
- Embedded C/C++
- ESP32 Libraries
- RFID Library (MFRC522)
- LiquidCrystal_I2C Library

---

## System Architecture

### Working Principle
1. The user scans the RFID card/tag.
2. The system verifies the RFID UID.
3. If authentication is successful:
   - Relay activates
   - Wireless charging starts
   - Energy metering begins
4. Voltage and current values are monitored in real time.
5. Charging status and readings are displayed on the LCD.
6. Unauthorized users are denied access.

---

## Wireless Power Transfer
The system uses inductive coupling for wireless energy transfer between the transmitter coil and receiver coil. When AC current flows through the transmitter coil, it creates a varying magnetic field that induces voltage in the receiver coil, enabling contactless charging.

---

## Real-Time Energy Metering
The charging station continuously monitors:
- Voltage
- Current
- Charging status

The measured values are displayed on the LCD for live monitoring and system validation.

---




---

## Applications
- Smart EV charging stations
- Contactless charging systems
- RFID-secured charging infrastructure
- Smart parking systems
- IoT-based energy monitoring systems

---

## Future Scope
- Higher wireless charging speed
- Biometric based authentication 
- Mobile app integration
- IoT cloud monitoring
- Automatic billing system
- AI-based charging optimization
- Solar-powered charging station

---

## Results
- Successfully demonstrated wireless energy transfer
- Achieved RFID-based charging authorization
- Implemented live voltage and current monitoring
- Validated relay-controlled charging mechanism
- Demonstrated real-time LCD status updates

---

## Contributors
- Ayush Goswami

---

## License
This project is developed for educational and research purposes.
