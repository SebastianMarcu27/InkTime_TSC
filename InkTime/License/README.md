# InkTime Smartwatch – Hardware Design Project
# Sebastian MARCU - Faculty of Automatic Control and Computers

## Overview

InkTime is an open-source smartwatch designed to be low-cost, energy-efficient, and suitable for large-scale production. The project focuses on the complete hardware design of the device, starting from system specifications and ending with a manufacturable PCB and mechanical assembly.

The system integrates a low-power microcontroller, an e-paper display, sensors, power management circuitry, and user interaction modules into a compact wearable device.

---

## System Architecture

The smartwatch is built around the following main functional blocks:

* **Microcontroller Unit (MCU)** – Nordic nRF52840
* **Display Module** – E-Paper display with dedicated driving circuitry
* **Sensor Module** – IMU (BMA421) for motion detection
* **Power Management** – LiPo battery, charger (BQ25180), and DC/DC converter
* **User Interface** – Push buttons
* **Haptic Feedback** – Vibration motor driver (DRV2605)
* **Connectivity & Debug** – USB-C and SWD interface
* **Battery Monitoring** – Fuel gauge (MAX17048)

---

## Hardware Description

### Microcontroller (nRF52840)

The central processing unit of the system is the nRF52840, a low-power SoC with integrated BLE capabilities. It manages all peripherals and communication.

* Supply: 3.3V regulated
* Interfaces used:

  * SPI → E-paper display
  * I2C → IMU sensor and fuel gauge
  * GPIO → Buttons and control signals
  * SWD → Debugging

Decoupling capacitors (100nF and larger) are placed as close as possible to the power pins to ensure stable operation.

---

### Display System (E-Paper)

The smartwatch uses an e-paper display for ultra-low power consumption.

* Controlled via SPI interface
* Includes a dedicated **E-Paper drive circuit** (boost + control stage)
* Supporting components:

  * Inductors, diodes, MOSFETs
  * Multiple capacitors (EPD_Cx)

All EPD-related components are placed near the display connector to minimize trace length and noise.

---

### Motion Sensor (IMU – BMA421)

The BMA421 accelerometer provides motion detection capabilities.

* Interface: I2C
* Placement: isolated from power circuitry to reduce noise
* Includes local decoupling capacitor and pull-up resistors

---

### Power Management

#### LiPo Charger (BQ25180)

* Handles battery charging via USB
* Includes input/output filtering capacitors
* Located near USB input for efficiency

#### DC/DC Converter

* Provides stable 3.3V supply
* Includes:

  * Inductor (L7)
  * Bulk capacitors
* Placed compactly to reduce switching noise

---

### Battery & Fuel Gauge (MAX17048)

* Measures battery voltage and charge level
* Connected via I2C
* Includes test pads for battery debugging

---

### Haptic Driver (DRV2605)

* Drives a vibration motor for user feedback
* Placed away from RF section to avoid interference
* Includes local capacitors

---

### User Input (Buttons)

* Three push buttons (UP, ENTER, DOWN)
* Each includes:

  * Pull-up resistor (10kΩ)
  * Debounce capacitor

---

### USB Interface

* USB-C connector for power and communication
* ESD protection (USBLC6)
* Proper placement near board edge

---

### RF & Antenna

* Integrated RF path with matching network:

  * Inductors (L1, L2, L3)
  * Capacitors (C3, C4, C22)
* Antenna (ANT1) placed at PCB edge
* No copper or routing under antenna region (critical requirement)

---

## PCB Design Considerations

* 2-layer PCB with ground planes
* Power traces: minimum width 0.3 mm
* Signal traces: minimum width 0.15 mm
* No 90° angles in routing
* Minimal vias for power lines
* Decoupling capacitors placed very close to IC pins
* Via stitching applied near RF section
* Antenna keepout respected (no routing or copper underneath)

---

## Mechanical Design

The mechanical assembly includes:

* PCB with mounted components
* LiPo battery (modeled as simple volume)
* E-paper display module
* Protective enclosure (simplified housing)

An exploded view was created to visualize the internal structure and component placement.

---

## Manufacturing Outputs

The project includes all necessary files for production:

* Gerber files (PCB fabrication)
* Bill of Materials (BOM)
* Pick and Place file (component placement)
* 3D STEP model (mechanical integration)

---

## Design Files Structure

* **Hardware/** – schematic and PCB design files
* **Manufacturing/** – gerbers, BOM, CPL
* **Mechanical/** – 3D models
* **Images/** – PCB and 3D renders

---

## Conclusion

The InkTime smartwatch hardware design successfully integrates multiple subsystems into a compact and manufacturable solution. The design follows industry best practices for PCB layout, power integrity, and RF design.

The project is ready for prototyping and further validation stages.

---
