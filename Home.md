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

1. **[ESP32 WROOM/Feather Dev Module](https://mischianti.org/doit-esp32-dev-kit-v1-high-resolution-pinout-and-specs/)** 
2. **[TFT ILI9163C Display](https://www.amazon.com/HiLetgo-Colorful-Display-128X128-Replace/dp/B073R6SQRY/ref=sr_1_22_sspa?crid=H2I121E6G4RO&dib=eyJ2IjoiMSJ9.dffe1GO9Z8XU7kllshOFHe8tAgU5E1d6Mvu2GLunbPeIgki6glu3eKHunicxsKA5nRSheK75CiQlo-uIewhw5eY-yCnzB2oCpyYdcaG3D4sjXlCtdphTc0QMBaqLh1gMoZM_mhJTrwfQbCnqjQftCW8OfVF7KHrYe3tns-oqwOZ9viwDm1rHJhPTOFKZuf7yQKdRseTXO3PyTaRyPuohEvByxz9MeJLmG8qZs1nEh5SWACh7jRVNv4bLmsqsFveOsixWZIUefVhjgk2kXmHr3c02SWhXvO4aZ_m-etLtOFE.1LNkh0exeJsIkzsHkJ4HxJ3l0779IpPEQZE_Yp3kNuw&dib_tag=se&keywords=oled+display+red&qid=1731554330&s=industrial&sprefix=oled+display+red%2Cindustrial%2C126&sr=1-22-sspa&sp_csd=d2lkZ2V0TmFtZT1zcF9idGY&psc=1)**
3. **[Adafruit Fingerprint Sensor (UART-based)](https://www.amazon.com/dp/B07BQ9VNWR?ref=ppx_yo2ov_dt_b_fed_asin_title)**
4. **MFRC522 RFID Module**
5. **[Electromagnetic Solenoid Lock](https://www.amazon.com/Atoplee-Electric-Assembly-Solenoid-27X29X18mm/dp/B01FH1JCPU?crid=3NDCQGPRHSZXJ&dib=eyJ2IjoiMSJ9.UmXYoNruDaGbfeGTkz2c6suMnOTARkIbCksEBLP2i0nBWgRbz1TmX0T5QwHghBjv_GYsVZOd80WTBXjulFeJpkhhlAZhgameapeqUTJftSZu1BfowxkOu5rF_e9dYXAMZ2cEuemWEAD9BG-PDN3HpQPHF6-_e4OHLikOqSt5MikGFZ0MtxQvX4dm37kC7Zfrf-ObTz03rchcfgTY_pMJOQ.kPJHadC60HIWO_xIuaXOLvGt6ALa7W4reESVo4g1cQQ&dib_tag=se&keywords=arduino%2Blocks&qid=1730398371&sprefix=arduino%2Blocks%2Caps%2C158&sr=8-1&th=1)**
6. **[SRD-05VDC-SL-C 1-Channel 5V Relay](https://www.amazon.com/dp/B0B1ZHXXXD?ref=ppx_yo2ov_dt_b_fed_asin_title)**
7. **[LM317T Voltage Regulator](https://www.amazon.com/Chanzon-Adjustable-Voltage-Regulator-Transistor/dp/B083TX8964/ref=sr_1_3?crid=1E8T3EMH9A51U&dib=eyJ2IjoiMSJ9.Rj75f9PtR49bF8FtWeVUrEnbo7XjWGYke_c1Z9rl54LfBDl1P_B_itGW6hVuaEJjXfxLhIUTGlsdIZQh1B7PiubEaHZevFS_VPHMZd-EyJuv5rbhPRP-exxiO6xIHlITKWK3Gz1Grf6VJZg0GbRd-meBL7d8gMZ-b5j-tbXa3i1epcN4A1nlGECNyOH5lN9NJcmVb89NYAm8u8YQRWavONGLbHsZprXFR5u67pYnBZ2iNKeMZnCXJzYM4ZxiAHXq5NI18On-30HSPMoOpHX8FKpg--xE4y2y_XtVsPomQl0.x7adIKuM39UQpImnRZ_jJY7OgkWN1qSuZO6MHyyD_B8&dib_tag=se&keywords=lm317t&qid=1731554984&s=industrial&sprefix=lm317t%2Cindustrial%2C141&sr=1-3)**
8. Miscellaneous Jumper Wires | Jumper Wires for connections            | Various      |

---

## Pin Connections

Below is a detailed list of the pin connections between the **ESP32 WROOM** and the various modules used in the project.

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

### Fingerprint Sensor

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| BLUE (Vtouch)   | ---              |
| RED (Vin)       | 3.3V or 5V       |
| YELLOW (Sout)   | ---              |
| GREEN (TD)      | GPIO16 (RX_PIN)  |
| WHITE (RD)      | GPIO17 (TX_PIN)  |
| BLACK (GND)     | GND              |

### RFID Sensor (MFRC522)

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| SDA (SS)        | GPIO5            |
| SCK             | GPIO18           |
| MOSI            | GPIO23           |
| MISO            | GPIO19           |
| IRQ             | ---              |
| GND             | GND              |
| RST             | GPIO3            |
| VCC             | 3.3V             |

### DC Power Adapter (12V)

| **Module**      | **ESP32 Pin**    |
|-----------------|------------------|
| -Pin            | ---              |
| +Pin (GND)      | GND              |
| 5V              | ---              |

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
   - If the tag is recognized, authentication is successful.
   - If RFID fails, the system will prompt for a fingerprint scan.
   - The system will display whether the fingerprint matches any stored records.
3. **Unlock Phase**: If authentication is successful, the relay is triggered, unlocking the lockbox for a pre-set time.
4. **Timeout Phase**: After the timeout period, the system will lock the box again.

---

## Bill of Materials

1. **ESP32 WROOM/Feather Dev Module**           | $7.99  |
2. **TFT ILI9163C Display**                      | $7.99  |
3. **Fingerprint Sensor**                        | $16.99 |
4. **RFID Reader (MFRC522)**                    | $8.99  |
5. **Electromagnetic Solenoid Lock**            | $10.99 |
6. **5V 1-Channel Relay**                       | $5.99  |
7. **LM317T Voltage Regulator**                 | $3.99  |
8. **Miscellaneous Jumper Wires**               | $5.00  |

**Total Estimated Cost**: $66.94

---

## License

This project is licensed under the **GPL-3.0 License**. See the [LICENSE](LICENSE) file for more details.

---

## Notes

- **ESP32_Feather_Wifi_Database** is no longer needed, and all references have been removed.
- Ensure all **pin connections** match the specifications above for proper functionality.
