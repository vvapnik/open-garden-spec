# Open Garden Protocol (OGP) Specification
**Version:** 0.1  
**Status:** MVP Standard  
**Architecture:** Master-Slave (I2C)  
**License:** Open Source

## 1. Electrical Specification
To ensure stability, noise immunity, and compatibility with modern microcontrollers, the OGP utilizes a dual-voltage rail system.

* **Logic Level:** 3.3V DC (Strict). All SDA, SCL, and EN lines must operate at 3.3V logic.
* **Logic Power:** 3.3V DC. Used to power microcontrollers (e.g., ATtiny, ESP32) and sensors.
* **System Power:** 12V DC. Dedicated high-current rail for actuators (pumps, fans, LED arrays).
* **Common Ground:** All modules MUST share a common GND reference.
* **Bus Speed:** Fixed at 100 kbps (Standard Mode) for maximum reliability over physical connectors.

## 2. Connector Pinout
OGP-compliant modules use a standardized 6-pin modular connector:

| Pin | Name | Level | Description |
| :-- | :--- | :---- | :--- |
| 1   | 12V  | Power | Actuator power supply |
| 2   | GND  | -     | Common Ground |
| 3   | 3.3V | Logic | Microcontroller & Sensor power |
| 4   | SDA  | 3.3V  | I2C Serial Data |
| 5   | SCL  | 3.3V  | I2C Serial Clock |
| 6   | EN   | 3.3V  | Daisy-chain Address Enable (In/Out) |

## 3. Enumeration & Addressing (Daisy-Chain)
OGP uses a physical "Pass-through" logic to handle module positioning and dynamic addressing.

1.  **Boot State:** All Slave modules pull their `EN_OUT` to LOW.
2.  **Activation:** The Master asserts HIGH (3.3V) on the `EN` line of the first module.
3.  **Registration:**
    * The module detecting HIGH on its `EN_IN` responds to the **Default Address (0x00)**.
    * Master reads `DEVICE_CLASS` and assigns a unique 7-bit I2C address by writing to the `SET_ADDR` register.
    * Upon successful address assignment, the module pulls its `EN_OUT` to HIGH.
4.  **Chain Reaction:** The HIGH signal from Module $N$ enables the `EN_IN` of Module $N+1$.
5.  **Termination:** The Master stops when no device responds to the address `0x00`.

## 4. Register Map
All communication is performed by reading or writing to 8-bit registers.

### 4.1 System Block (0x00 - 0x1F)
| Reg  | Access | Name | Format | Description |
| :--- | :----: | :--- | :----- | :---------- |
| 0x00 | R      | `PROT_VER` | `uint8` | Protocol version (0x10 = v1.0) |
| 0x01 | R      | `CLASS`    | `uint8` | 0x01: Light, 0x02: Water, 0x03: Climate |
| 0x02 | R      | `STATUS`   | `uint8` | 0: OK, 1: Error, 2: Busy |
| 0x03 | W      | `SET_ADDR` | `uint8` | Set 7-bit I2C address |
| 0x04 | R      | `EP_COUNT` | `uint8` | Total number of functional endpoints |

### 4.2 Capability Descriptors (0x20 - 0x3F)
Each endpoint (EP) is described by a 3-byte tuple starting from 0x20.
* **Byte 0:** Type ID (e.g., 0x40 = Moisture).
* **Byte 1:** Mode (0x01: Read, 0x02: Write, 0x03: R/W).
* **Byte 2:** Data Format (0x01: Binary, 0x05: Percent, 0x0A: Raw16).

### 4.3 Data Block (0x40 - 0xBF)
Standardized region for sensor readings and actuator control.
* `0x40`: Endpoint 1 Data
* `0x42`: Endpoint 2 Data (if 16-bit)

## 5. Standard Type IDs 
| ID   | Category | Name | Format | Description |
| :--- | :------- | :--- | :----- | :---------- |
| 0x40 | Sensor   | Moisture | `uint16`| Raw ADC value |
| 0x41 | Sensor   | Temp     | `int16` | Value in 0.1°C units |
| 0x42 | Sensor   | Humidity | `uint8` | Relative humidity in % |
| 0x80 | Actuator | Relay    | `0 / 1` | Binary On/Off |
| 0x81 | Actuator | Dimmer   | `0-255` | PWM intensity |

## 6. Best Practices
* **Power Isolation:** 12V actuators must be switched via MOSFETs/Relays with proper flyback protection to avoid I2C bus resets.
