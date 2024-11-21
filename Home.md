# ECE411Practicum - Fingerprint + RFID Lockbox

Welcome to the **Fingerprint + RFID Lockbox** GitHub Wiki. This wiki contains documentation, setup guides, and additional information about the project, which integrates **fingerprint recognition** and **RFID authentication** to secure a lockbox using the **ESP32 Wroom** module.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Hardware Setup](#hardware-setup)
3. [Software Setup](#software-setup)
4. [System Functionality](#system-functionality)
5. [Testing](#testing)
6. [Troubleshooting](#troubleshooting)
7. [Team Meeting Notes](#team-meeting-notes)
8. [Contributing](#contributing)
9. [License](#license)

---

## Project Overview

### Description:

The **Fingerprint + RFID Lockbox** system uses **fingerprint authentication** and **RFID** to control access to a secure box. The system includes the following features:
- **Fingerprint Sensor:** Uses the **Adafruit Fingerprint Sensor** to authenticate users.
- **RFID Scanner:** Uses the **MFRC522 RFID module** to read and authenticate RFID tags.
- **Relay Lock Mechanism:** Unlocks the box when both authentication methods succeed.
- **ESP32 Wroom:** The central microcontroller that controls all hardware and system logic.
- **TFT Display:** Provides visual feedback to the user.

### Key Components:
- **ESP32 Wroom** module
- **Adafruit Fingerprint Sensor** (UART-based)
- **MFRC522 RFID Module**
- **TFT ILI9163C Display**
- **Relay for lock mechanism**

---

## Hardware Setup

### Pin Connections:
Refer to the table below for the pin definitions of the ESP32 and connected modules:

| **Component**             | **ESP32 Pin** |
|---------------------------|---------------|
| **TFT Display (ILI9163C)** | GPIO 15 (CS), GPIO 2 (DC), GPIO 4 (A0), GPIO 18 (SCK) |
| **Fingerprint Sensor**     | GPIO 16 (RX), GPIO 17 (TX) |
| **RFID Module (MFRC522)**  | GPIO 5 (CS), GPIO 3 (RST) |
| **Relay**                  | GPIO 32 |

### Wiring Diagram:
You can include a visual wiring diagram of the system. A useful tool for this could be **Fritzing** or **Tinkercad**.

---

## Software Setup

### Required Libraries:
To get started with the system, ensure you have the following libraries installed in your IDE:
- **Adafruit Fingerprint Sensor Library**
- **MFRC522 RFID Library**
- **Adafruit GFX Library**
- **TFT ILI9163C Library**

### IDE Setup:
1. **Install ESP32 Board**:
   - Open the Arduino IDE and go to **File** > **Preferences**.
   - Add the following URL to the **Additional Boards Manager URLs** field:
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
     ```
   - Go to **Tools** > **Board** > **Boards Manager**, search for **ESP32**, and install the package.
   
2. **Install Libraries**:
   - Go to **Sketch** > **Include Library** > **Manage Libraries** and search for the libraries:
     - **Adafruit Fingerprint Sensor Library**
     - **MFRC522**
     - **Adafruit GFX Library**
     - **TFT ILI9163C Library**

---

## System Functionality

### RFID Authentication:
The system first prompts the user to scan their RFID tag. If the tag is valid, the system proceeds to fingerprint authentication.

### Fingerprint Authentication:
Once the RFID tag is authenticated, the user is prompted to place their finger on the fingerprint sensor. If the fingerprint matches an enrolled user, the system grants access.

### Lock Mechanism:
Upon successful authentication (RFID + fingerprint), the system triggers the relay to unlock the box for a predefined duration (e.g., 5 seconds). After the timeout, the relay is deactivated, locking the box again.

### TFT Display Feedback:
The system provides feedback via the TFT display at various stages:
- **Booting up**
- **Initializing components**
- **Access granted/denied messages**
- **Unlocking/locking animations**

---

## Testing

### Testing RFID:
1. Upload the **RFID_Module** test code to the ESP32.
2. Open the serial monitor to view the detected RFID UID.
3. Ensure the system correctly recognizes valid and invalid RFID tags.

### Testing Fingerprint:
1. Upload the **Fingerprint Sensor Module** test code.
2. Verify that the fingerprint sensor can capture and store fingerprints.
3. Test fingerprint authentication with enrolled users.

### Complete System Test:
1. Upload the **Fully Integrated Module** code to the ESP32.
2. Test the entire authentication flow (RFID → Fingerprint → Unlock).
3. Ensure the lock mechanism operates correctly.

---

## Troubleshooting

- **Fingerprint Sensor Not Responding:**
  - Check the wiring of the fingerprint sensor.
  - Ensure the sensor is initialized correctly in the code (`finger.verifyPassword()`).
  - Recalibrate the sensor if necessary.

- **RFID Not Detected:**
  - Ensure the RFID module is correctly connected to the ESP32.
  - Double-check the **CS** and **RST** pin definitions in the code.
  - Test the RFID module using a simple RFID reader sketch.

- **Relay Not Unlocking:**
  - Check the relay wiring and ensure it is receiving the correct signal from the ESP32.
  - Test the relay manually to ensure it functions properly.

---

## Team Meeting Notes

The **Team Meeting Notes** section will contain meeting summaries, discussions, and decisions made by the team during development. It helps in tracking the project's progress and organizing tasks.

---

## Contributing

If you would like to contribute to this project, please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Commit your changes.
4. Open a pull request with a description of your changes.

---

## License

This project is licensed under the **GPL-3.0 License**. See the [LICENSE](LICENSE) file for more details.

---
