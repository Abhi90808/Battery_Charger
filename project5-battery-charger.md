# USB-C Li-Ion Battery Charger with Protection — PCB Design

> A complete single-cell Li-Ion battery charging and protection circuit with USB-C input. Integrates the TP4056 charger IC, DW01A cell protection IC, and FS8205A dual MOSFET protection switch — all on a compact 2-layer PCB, DRC verified and Gerber-ready.

---

## Overview

This project is a **USB-C powered Li-Ion battery charger with integrated cell protection** — a complete power management solution for single-cell 3.7V Li-Ion or LiPo batteries. It is the kind of circuit found in wireless sensors, portable IoT devices, wearables, and rechargeable embedded products.

The design integrates three key functions on a single board:
1. **Charging** — TP4056 handles constant-current / constant-voltage (CC/CV) charging with programmable charge current
2. **Cell protection** — DW01A monitors cell voltage and current to prevent overcharge, over-discharge, and short-circuit
3. **USB-C input** — CC resistors (5.1kΩ) on both CC pins for proper USB-C power delivery negotiation (5V/500mA from a standard charger)

This project demonstrates power electronics design skills that are in high demand for IoT and portable product development.

---

## Specifications

| Parameter              | Value                              |
|------------------------|------------------------------------|
| Input                  | USB-C (5V)                         |
| Charge IC              | TP4056                             |
| Charge Current         | 1A (programmable via RPROG)        |
| Charge Voltage         | 4.2V (Li-Ion standard)             |
| Charge Topology        | CC/CV (constant current / constant voltage) |
| Protection IC          | DW01A                              |
| Protection FET         | FS8205A (dual N-channel MOSFET)    |
| Overcharge Protection  | 4.28V cutoff                       |
| Over-discharge Protect | 2.5V cutoff                        |
| Short-circuit Protect  | Yes (DW01A + FS8205A)              |
| Battery Connector      | JST PH 2.0mm, 2-pin               |
| Status LEDs            | Charging (red) / Full (blue)       |
| PCB Layers             | 2                                  |
| Board Status           | Design complete, DRC passed        |
| Tool                   | KiCad                              |

---

## Design Highlights

### USB-C CC Resistors for Proper Negotiation
Both CC1 and CC2 pins are pulled down through 5.1kΩ resistors to GND — the correct method for a USB-C power sink device. This signals to USB-C chargers that the device accepts 5V, ensuring compliance with the USB-C specification and preventing damage from non-compliant adapters.

### TP4056 CC/CV Charging
The TP4056 delivers textbook Li-Ion charging behaviour: constant current phase (1A, set by a 1.2kΩ RPROG resistor) until the cell reaches 4.2V, then constant voltage phase with current tapering until full. CHRG and STDBY LED indicator pins are used to drive status LEDs.

### DW01A + FS8205A Cell Protection
The DW01A monitors cell voltage and pack current via a sense resistor. It drives the FS8205A dual-MOSFET switch to disconnect the battery under fault conditions:
- **Overcharge** (>4.28V) → charge FET off
- **Over-discharge** (<2.5V) → discharge FET off
- **Short circuit / overcurrent** → both FETs off instantly

### Thermal Considerations
The TP4056 has an internal thermal regulation feature — it automatically reduces charge current if junction temperature exceeds 120°C. Copper pour around the IC provides a heatsinking path on the PCB, helping maintain full 1A charge rate in normal ambient conditions.

### Compact Form Factor
All components fit on a compact 2-layer board. Charge path traces are widened to handle 1A continuous current. Ground plane on bottom layer for thermal and noise performance.

---

## Repository Structure

```
project5-usbc-battery-charger/
├── schematic/
│   └── usbc_lipo_charger.kicad_sch
├── pcb/
│   └── usbc_lipo_charger.kicad_pcb
├── gerbers/
│   ├── usbc_lipo_charger.GTL
│   ├── usbc_lipo_charger.GBL
│   ├── usbc_lipo_charger.GTO
│   ├── usbc_lipo_charger.GTS
│   ├── usbc_lipo_charger.GBS
│   └── usbc_lipo_charger.DRL
├── bom/
│   └── bom.csv
└── README.md
```

---

## Bill of Materials

| Ref      | Component              | Part Number  | Package  |
|----------|------------------------|--------------|----------|
| U1       | Li-Ion Charger IC      | TP4056       | SOP-8    |
| U2       | Battery Protection IC  | DW01A        | SOT-26   |
| Q1       | Dual Protection MOSFET | FS8205A      | SOT-23-6 |
| J1       | USB-C Connector        | USB Type-C   | SMD      |
| J2       | Battery Connector      | JST PH 2.0   | Through-hole |
| R1       | Prog Resistor          | 1.2kΩ (1A)   | 0402     |
| R2, R3   | CC Pull-down           | 5.1kΩ        | 0402     |
| R4       | Current Sense          | 100mΩ        | 0402     |
| R5       | Charging LED Resistor  | 1kΩ          | 0402     |
| R6       | Full LED Resistor      | 1kΩ          | 0402     |
| LED1     | Charging Indicator     | Red, 2V, 20mA| 0402     |
| LED2     | Full Indicator         | Blue, 3V, 20mA| 0402    |
| C1, C2   | Decoupling Caps        | 100nF        | 0402     |
| C3       | BAT Bulk Cap           | 10µF         | 0805     |

---

## Charge Current Programming

```
RPROG = 1200 / IBAT (kΩ)

For 1A charge current:
RPROG = 1200 / 1000 = 1.2kΩ

For 500mA charge current:
RPROG = 1200 / 500 = 2.4kΩ → use 2.4kΩ
```

---

## Skills Demonstrated

- Li-Ion battery charger IC integration (TP4056)
- Battery protection circuit design (DW01A + FS8205A)
- USB-C sink implementation with CC resistors
- Power path design and trace width calculation for 1A
- CC/CV charge topology understanding
- KiCad DRC and Gerber export

---

## Use Cases

- Portable IoT sensor nodes
- Wearable electronics
- Wireless MCU boards with battery backup
- Handheld instruments
- Rechargeable embedded products

---

## Project Status

| Stage            | Status       |
|------------------|--------------|
| Schematic        | ✅ Complete  |
| PCB Layout       | ✅ Complete  |
| DRC              | ✅ Passed    |
| Gerbers Exported | ✅ Ready     |
| Fabricated       | ⬜ Not yet   |
| Tested           | ⬜ Not yet   |

---

## About the Designer

Self-taught PCB designer specializing in KiCad — IoT, embedded systems, and industrial control boards.
Available for freelance PCB design work: schematic capture, layout, DRC review, and Gerber preparation.

🔗 GitHub: [@your-username]
📧 [your.email@example.com]
🌐 [your-portfolio-link]
