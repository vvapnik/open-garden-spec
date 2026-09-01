# Open Garden Protocol (OGP) Specification
**Version:** 0.3(WIP)  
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
| 0x01 | R      | `STATUS`   | `uint8` | Device status (0: OK, 1: Error, 2: Busy) |
| 0x02 | R      | `CLASS`    | `uint8` | Device Class (0x01: Light, 0x02: Water, 0x03: Climate) |
| 0x03 | R      | `EP_COUNT` | `uint8` | Total number of functional endpoints |
| 0x04 | R      | `SYS_FLAGS`| `uint8` | System Flags (Bit 0: IS_ANCHOR, Bit 1: HAS_BLUEPRINT) |
| 0x05 | W      | `SET_ADDR` | `uint8` | Set assigned 7-bit I2C address |
| 0x06 | W      | `RESTART`  | `uint8` | Force module restart (Write 0x01: Soft, 0x02: Hard) |
| 0x07 | R/W    | `PLANT_UID_0` | `uint8` | Plant UID Byte 0 (LSB) |
| 0x08 | R/W    | `PLANT_UID_1` | `uint8` | Plant UID Byte 1 |
| 0x09 | R/W    | `PLANT_UID_2` | `uint8` | Plant UID Byte 2 |
| 0x0A | R/W    | `PLANT_UID_3` | `uint8` | Plant UID Byte 3 (MSB) |
| 0x0B | R      | `BP_UID_0` | `uint8` | Blueprint UID Byte 0 (LSB) |
| 0x0C | R      | `BP_UID_1` | `uint8` | Blueprint UID Byte 1 |
| 0x0D | R      | `BP_UID_2` | `uint8` | Blueprint UID Byte 2 |
| 0x0E | R      | `BP_UID_3` | `uint8` | Blueprint UID Byte 3 (MSB) |
| 0x0F..0x1F | - | `RESERVED` | -     | Reserved for future system extensions (17 bytes) |

#### System Flags & Identifiers

##### System Flags (SYS_FLAGS, 0x04)
* **Bit 0 (`IS_ANCHOR`):**
  * `0`: Auxiliary / Non-anchor module (e.g., shared lighting, main pump, ambient sensors).
  * `1`: Anchor module tied directly to a physical plant position (e.g., container, pot, hydroponic slot).
* **Bit 1 (`HAS_BLUEPRINT`):**
  * `0`: Generic device. Profile descriptors are loaded via fallback mechanism (0x20-0x3F).
  * `1`: Blueprint UID supported (0x0B-0x0E).
* **Bits 2–7:** Reserved for future use.

##### Plant Unique Identifier (PLANT_UID, 0x07 - 0x0A)
Holds a 32-bit (`uint32`) ID of the plant instance associated with the module.
* **Sentinel Value (`NO_UID`):** `0xFFFFFFFF` indicates no plant assigned or unsupported feature.

###### Anchor Modules (`IS_ANCHOR == 1`):
Mandatory support. MUST store and persist `PLANT_UID` in non-volatile memory (NVS/EEPROM).
* **Read:** Returns the stored 32-bit Plant UID (or `0xFFFFFFFF` if unassigned).
* **Write:** Writes and persists the new Plant UID into NVS/EEPROM.

###### Non-Anchor Modules (`IS_ANCHOR == 0`):
Optional support.
* Modules MAY store and return `PLANT_UID` if required by their logic or available hardware resources.
* Modules that DO NOT support UID storage MUST return `0xFFFFFFFF` (`NO_UID`) on reads and silently ignore write operations (No-Op).

##### Blueprint Unique Identifier (BP_UID, 0x0B - 0x0E)
Holds a 32-bit (`uint32`) ID of the module's blueprint template.
* **Sentinel Value (`NO_BLUEPRINT`):** `0x00000000` or `0xFFFFFFFF` indicates a generic module without an assigned blueprint (requires dynamic descriptor parsing via 0x20-0x3F).

### 4.2 Capability Descriptors (0x20 - 0x3F)
Each endpoint (EP) is described by a 3-byte tuple starting from 0x20.
* **Byte 0:** Type ID (e.g., 0x40 = Moisture).
* **Byte 1:** Mode (0x01: Read, 0x02: Write, 0x03: R/W).
* **Byte 2:** Data Format (0x01: Binary, 0x05: Percent, 0x0A: Raw16).

### 4.3 Data Block (0x40 - 0xBF)
Standardized region for sensor readings and actuator control.
* `0x40`: Endpoint 1 Data
* `0x42`: Endpoint 2 Data (if 16-bit)

## 6. Standard CLASS IDs 
| Class ID | Name | Description | Typical Endpoints |
| :---: | :--- | :--- | :--- |
| `0x01` | **Plant Container** | Modules tied directly to an individual plant slot/pot/hydroponic container. Usually designated as Anchor modules (`IS_ANCHOR = 1`). | Soil moisture, root zone temp, local drip valve, status LED |
| `0x02` | **Light** | Modules controlling plant illumination (shared or individual light arrays). | PWM dimmers, spectrum channels (PAR/UV/IR), light sensors |
| `0x03` | **Water Supply** | Central irrigation, nutrient dosing, and water management modules. | Pumps, main solenoids, water level sensors, EC/pH sensors |
| `0x04` | **Climate** | Environmental monitoring and microclimate control units. | Ambient temp/humidity, CO2 sensors, intake/exhaust fans, heaters |
| `0xFF` | **Custom / Unspecified** | Vendor-specific or experimental modules not fitting standard categories. | Defined by endpoints descriptor or Blueprint |

## 6. Standard Type IDs 
| ID   | Category | Name | Format | Description |
| :--- | :------- | :--- | :----- | :---------- |
| **Sensors (0x40 - 0x7F)** | | | | |
| Sensor   | Moisture | `uint16`| `0 - 65535`   | Raw ADC / capacitance reading. Master maps 0–100% via dry/wet calibration points. |
| 0x41 | Sensor   | Temp     | `int16` | `0.1 °C`      | Temperature fixed-point ($Value = \text{Reg} / 10$). Range: -3276.8°C to +3276.7°C. |
| 0x42 | Sensor   | Humidity | `uint8` | `1 %`         | Relative humidity ($0 - 100\%$). |
| 0x43 | Sensor   | Light    | `uint32`| `1 Lux` or Raw| Uncalibrated illuminance or raw optical sensor count. |
| 0x44 | Sensor   | Weight   | `uint32`| Raw / `1 g`   | Raw strain-gauge/HX711 reading or raw grams before tare adjustment. |
| 0x45 | Sensor   | Distance | `uint16`| `1 mm`        | Distance in mm (ultrasonic / ToF sensor raw range). |
| 0x46 | Sensor   | Water Level | `uint16`| `1 %`        |Water Level in tank |
| **Actuators (0x80 - 0xBF)** | | | | |
| 0x80 | Actuator | Relay        | `0 / 1` | Generic binary switch (Off / On) |
| 0x81 | Actuator | Dimmer       | `0-255` | Generic PWM intensity control |
| 0x82 | Actuator | Water Valve  | `0 / 1` | Solenoid / motorized valve control (0: Closed, 1: Open) |
| 0x83 | Actuator | Light Switch | `0 / 1` | Dedicated lighting binary toggle (0: Off, 1: On) |
| 0x84 | Actuator | Water Pump   | `0-255` | Variable speed pump intensity (0: Off, 255: Max Speed) |
| 0x85 | Actuator | Vibro        | `0-255` | Vibration motor intensity / frequency |
| **Widgets & External Devices (0xC0 - 0xFF)** | | | | |
| 0xC0 | Widget   | Camera       | `uint8` | External streaming module flag. Communicates out-of-band (0: Offline, 1: Active) |

## 6. Best Practices
* **Power Isolation:** 12V actuators must be switched via MOSFETs/Relays with proper flyback protection to avoid I2C bus resets.
