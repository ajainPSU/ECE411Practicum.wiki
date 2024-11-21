# ECE411 Practicum - Fingerprint + RFID Lockbox

## Team Members
- Felix Moss
- Davyd Gamza
- Alex Jain
- Anthony Le

## Project Overview

This project integrates an **ESP32 WROOM** microcontroller with a **Fingerprint Sensor**, **RFID Reader**, **OLED Display**, and a **Relay** module to create an **Access Control System**. The system uses both **RFID** and **Fingerprint** authentication to unlock a lockbox for a defined period of time. 

---

## Table of Contents
1. [Project Description](#project-description)
2. [Hardware Requirements](#hardware-requirements)
3. [Pin Connections](#pin-connections)
4. [Code Overview](#code-overview)
5. [Bill of Materials](#bill-of-materials)
6. [License](#license)

---

## Project Description

The **Fingerprint + RFID Lockbox** uses the **ESP32 WROOM** microcontroller to handle authentication using two modules:
- **Fingerprint Sensor (UART-based)**: This captures fingerprint data for verification.
- **RFID Reader (MFRC522)**: This reads RFID tags for access control.

The system uses a **TFT OLED Display** to provide feedback and instructions during the authentication process. Upon successful authentication (either through RFID or Fingerprint), the **Relay** module is activated to unlock the door or box for a defined duration.

---

## Hardware Requirements

1. **ESP32 WROOM/Feather Dev Module**
2. **TFT ILI9163C Display**
3. **Adafruit Fingerprint Sensor (UART-based)**
4. **MFRC522 RFID Module**
5. **Relay for lock mechanism**
6. **12V DC Power Adapter**

---

## Pin Connections

Below is a detailed list of the pin connections between the **ESP32 WROOM** and the various modules used in the project.

---

### OLED Display (ILI9163C)

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| VCC             | 3.3V             |
| GND             | GND              |
| CS              | GPIO15           |
| RESET           | GPIO4            |
| A0              | GPIO2            |
| SDA             | GPIO23           |
| SCK             | GPIO18           |
| LED             | 3.3V             |

---

### Fingerprint Sensor

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| BLUE (Vtouch)   | ---              |
| RED (Vin)       | 3.3V             |
| YELLOW (Sout)   | ---              |
| GREEN (TD)      | GPIO16 (RX_PIN)  |
| WHITE (RD)      | GPIO17 (TX_PIN)  |
| BLACK (GND)     | GND              |

---

### RFID Sensor (MFRC522)

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| SDA (SS)        | GPIO5            |
| SCK             | GPIO18           |
| MOSI            | GPIO23           |
| MISO            | GPIO19           |
| IRQ             | ---              |
| GND             | GND (on lock)    |
| RST             | GPIO3            |
| VCC             | 3.3V             |

---

### DC Power Adapter (12V)

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| -Pin            | ---              |
| +Pin (GND)      | GND              |
| 5V              | ---              |

---

### 5V 1-Channel Relay

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| COM             | VCC of lock      |
| NO              | -Pin on Power Adapter |
| IN              | GPIO32           |
| DC-             | GND              |
| DC+             | Vin              |

---

## Code Overview

The system is coded using **Arduino IDE** with specific libraries for interfacing with the fingerprint sensor, RFID reader, OLED display, and relay. The flow is as follows:

1. **Startup Phase**: Displays a welcome message on the OLED screen and initializes all connected modules.
2. **Authentication Phase**:
   - Scans for an RFID tag.
   - If the RFID tag matches, it prompts for fingerprint authentication.
   - If the fingerprint matches, it triggers the relay to unlock the system for a defined period.
3. **Feedback Phase**: Provides visual feedback on the OLED display for each step of the process.
   - Lock will trigger from feedback and then turn off from feedback.

---

## Bill of Materials

| **Component**              | **Description**                          | **Quantity** |
|----------------------------|------------------------------------------|--------------|
| ESP32 WROOM/Feather Module  | Microcontroller                          | 1            |
| Adafruit Fingerprint Sensor | UART-based Fingerprint Sensor           | 1            |
| MFRC522 RFID Reader        | RFID Module                              | 1            |
| TFT ILI9163C Display        | 1.44" TFT OLED                          | 1            |
| 5V 1-Channel Relay         | Relay to control locking mechanism       | 1            |
| 12V DC Power Adapter       | Power supply for relay and ESP32         | 1            |
| Miscellaneous Jumper Wires | Jumper Wires for connections            | Various      |

---

## License

This project is licensed under the **GPL-3.0 License**. See the [LICENSE](LICENSE) file for more details.

---

## Notes

- **ESP32_Feather_Wifi_Database** is no longer needed, and all references have been removed.
- Ensure all **pin connections** match the specifications above for proper functionality.
