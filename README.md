# TW-64 (Two-Wire-64bit-frame) Protocol Documentation

TW-64 is a proprietary serial communication protocol designed for low-bandwidth, high-reliability data exchange between microcontrollers (MCU). It follows a strict Master-Slave (Request-Response) architecture.

---
```
### 1. Overview
The protocol is optimized for AVR (ATtiny/ATmega) and ARM-based MCUs (STM32, Raspberry Pi).
It utilizes a two-wire physical layer where signal lines are pulled up to the supply voltage, similar to the 1-Wire standard.
A key rule of the protocol is that a Node never initiates communication unless explicitly polled by the Master.
```
---
```
### 2. Physical Layer Specifications
- Voltage Level: 3.3V
- Physical Connector: USB-A (Used strictly as a physical plug, not follow USB signaling)
- Pinout (USB-A):
    1: VCC (3.3V)
    2: TX
    3: RX
    4: GND
- Connection Speed: 1024 bit/s
- Max Devices per Hub: 15
- Max Distance: 10 meters between Hub and Node
- Hub Output: UART (for configuration and server uplink)
```
---
```
### 3. Logic Layer and Frame Structure
All frames are fixed-size: 64 bits (8 Bytes).

Byte Assignments:
- Byte #1: Start Sign (Command Type: ECHO, CONFIG, RESET)
- Byte #2: ID (4 bits) + Flags (4 bits for CRC/XOR, Data Type, and Variable Type)
- Byte #3: Master Command or Node Status
- Byte #4: Error Detection (XOR for low-power AVR, CRC8 for ARM units)
- Bytes #5-8: 32-bit Data Payload (int8, int16, int32, or float32)
```
---
```
### 4. Node Management and Configuration
Virgin-Mode Concept:
- New Nodes start with a default ID of 0 stored in EEPROM.
- A Node with ID 0 only responds to the CONFIG MASTER sign (0xBF).
- To configure a new Node, it must be the only "Virgin" device on the bus to avoid address conflicts.

Node Statuses:
- ALIVE: Device is operational.
- DEAD: Device is unresponsive; communication is disabled.
- CHECKING: Responds to system commands only.
- BROKEN: Device responds but sensor data is invalid.
- BUSY: Device is operational but requires more response time.
```
---
```
### 5. Master Table Structure
The Master Hub maintains a 180-byte internal table to track the state of all 15 possible nodes. Each entry (12 bytes per node) includes:
- Uptime: Tracks device activity (resets after 90 days).
- Last Command/Status: History of the most recent exchange.
- Node Status/Type: Health and hardware category.
- Response Time: Measured latency for performance monitoring.
- Data Persistence: Storage of the last valid 32-bit payload and checksum results.
```
---
```
### 6. Communication Examples

Ping Sequence:
1. Master sends 0xAF (ECHO) with PING flag.
2. Node responds with 0xAA (ECHO) and PASS PING status.
3. If no response is received after three attempts, Master marks Node as DEAD.

Sensor Data Retrieval:
1. Master requests data from a specific sensor type (e.g., Temperature 0x0_).
2. Node responds with a PASS DATA status and the sensor value in the payload bytes.
3. If the sensor hardware fails, Node returns a FAIL SENSOR status. After repeated failures, the Master issues a SOFT RESET or marks the device as BROKEN.
```
---
Created by Demichu5
