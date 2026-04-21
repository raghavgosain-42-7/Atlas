# ATLAS — ESP32-S3 + LTE/GNSS Embedded Controller

<img width="945" height="928" alt="Screenshot 2026-04-21 212720" src="https://github.com/user-attachments/assets/7373326e-08de-46ea-aed0-b3a9521f2d2d" />


ATLAS is a custom embedded hardware platform built around the **ESP32-S3** and **A7672S LTE/GNSS modem**, designed for industrial IoT, telemetry, vehicle systems, and remote monitoring applications.

It combines cellular connectivity, GNSS positioning, CAN communication, wide-input power support, and multiple peripheral interfaces into a compact production-ready design.

---

## Features

### Core Processing
- ESP32-S3-WROOM module
- Dual-core MCU with Wi-Fi + Bluetooth
- High-speed embedded control and communication

### Connectivity
- A7672S LTE modem
- Integrated GNSS support
- SIM card interface
- USB Type-C programming/debugging

### Power System
- 12V to 24V DC input support
- Buck converter + LDO regulation
- High-side PMOS power switching
- Separate regulated rails for 5V / 3.3V / 1.8V

### Communication Interfaces
- CAN Bus (TWAI)
- Multiple UART ports
- SPI interface
- I2C interface
- GPIO expansion headers

### Storage / Expansion
- microSD card support
- External IO headers

---

## Design Highlights

- Production-oriented schematic design
- Proper decoupling and bulk capacitance
- RF-aware LTE/GNSS routing considerations
- USB differential pair routing
- Mixed-voltage level shifting
- Reliable power sequencing
- Modular subsystem architecture

---

## Applications

- Vehicle tracking systems
- Industrial IoT nodes
- Fleet telemetry
- Smart agriculture devices
- Remote diagnostics units
- CAN-connected controllers
- Edge data logging systems

---

## Hardware Stack

<img width="814" height="822" alt="Screenshot 2026-04-21 212819" src="https://github.com/user-attachments/assets/fc6f816b-841b-48a5-abdf-dd19b803c577" />

| Block | Component |
|------|-----------|
| MCU | ESP32-S3 |
| LTE/GNSS | A7672S |
| CAN | TWAI + Transceiver |
| Power | Buck + LDO + PMOS |
| USB | Type-C |
| Storage | microSD |

---

## Repository Structure

```text
/Hardware
/Schematics
/PCB
/Firmware
/BOM
/Docs
