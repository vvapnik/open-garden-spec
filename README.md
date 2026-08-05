# Open Garden Protocol (OGP) Specification
**Version:** 0.2(WIP)  
**Status:** MVP Standard  
**Architecture:** Master-Slave (I2C)  
**License:** Open Source

## 1. Electrical Specification
To ensure stability, noise immunity, and compatibility with modern microcontrollers, the OGP utilizes a dual-voltage rail system.

* **Logic Level:** 5V DC. All SDA, SCL, and EN lines must operate at 3.3V logic.
* **Logic Power:** 5V DC. Used to power microcontrollers  and sensors.
* **System Power:** 12V DC. Dedicated high-current rail for actuators (pumps, fans, LED arrays).
* **Common Ground:** All modules MUST share a common GND reference.
* **Bus Speed:** Fixed at 100 kbps (Standard Mode) for maximum reliability over physical connectors.

## 2. Connector Pinout
OGP-compliant modules use a standardized 5-pin modular connector:

| Pin | Name | Level | Description |
| :-- | :--- | :---- | :--- |
| 1   | 12V  | Power | Actuator power supply |
| 2   | GND  | -     | Common Ground |
| 3   | SDA  | 5V  | I2C Serial Data |
| 4   | SCL  | 5V  | I2C Serial Clock |
| 5   | EN   | 5V  | Daisy-chain Address Enable (In/Out) |

## 3. Enumeration & Addressing (Daisy-Chain)
OGP uses a physical "Pass-through" logic to handle module positioning and dynamic addressing.

1.  **Boot State:** All Slave modules pull their `EN_OUT` to LOW.
2.  **Activation:** The Master asserts HIGH on the `EN` line of the first module.
3.  **Registration:**
    * The module detecting HIGH on its `EN_IN` responds to the **Default Address (0x08)**.
    * Master reads `DEVICE_CLASS` and assigns a unique 7-bit I2C address by writing to the `SET_ADDR` register.
    * Upon successful address assignment, the module pulls its `EN_OUT` to HIGH.
4.  **Chain Reaction:** The HIGH signal from Module $N$ enables the `EN_IN` of Module $N+1$.
5.  **Termination:** The Master stops when no device responds to the address `0x08`.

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
| 0x05 | R      | `SYS_FLAGS` | `uint8` | System Flags (Bit 0: IS_ANCHOR) |
| 0x06 | R/W     | `PLANT_UID_0` | `uint8` | Plant UID Byte 0 (LSB) |
| 0x07 | R/W     | `PLANT_UID_1` | `uint8` | Plant UID Byte 1 |
| 0x08 | R/W     | `PLANT_UID_2` | `uint8` | Plant UID Byte 2 |
| 0x09 | R/W     | `PLANT_UID_3` | `uint8` | Plant UIDByte 3 (MSB) |

####  System Flags & Plant Identification
#####  System Flags (SYS_FLAGS, 0x05)
Bit 0 (IS_ANCHOR):

0: Auxiliary / Non-anchor module (e.g., shared lighting, main pump, ambient sensors).
1: Anchor module tied directly to a physical plant position (e.g., container, pot, hydroponic slot).

Bits 1–7: Reserved for future use.



#### Plant Unique Identifier (PLANT_UID, 0x06 - 0x09)
Holds a 32-bit (uint32) ID of the plant instance associated with the module.

Sentinel Value (NO_UID): 0xFFFFFFFF indicates no plant assigned or unsupported feature.

##### Anchor Modules (IS_ANCHOR == 1):

Mandatory support. MUST store and persist PLANT_UID in non-volatile memory (NVS/EEPROM).

Read: Returns the stored 32-bit Plant UID (or 0xFFFFFFFF if unassigned).

Write: Writes and persists the new Plant UID into NVS/EEPROM.

##### Non-Anchor Modules (IS_ANCHOR == 0):

Optional support.

Modules MAY store and return PLANT_UID if required by their logic or available hardware resources.

Modules that DO NOT support UID storage MUST return 0xFFFFFFFF (NO_UID) on reads and silently ignore write operations (No-Op).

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
