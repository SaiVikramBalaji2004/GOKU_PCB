<div align="center">

# 🤖 GOKU 2.0 Rover Baseboard

**From breadboard prototype to a clean, 4-layer robotic power & control backbone.**

[![KiCad](https://img.shields.io/badge/KiCad-10.0.3-314CB0?style=for-the-badge&logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Revision](https://img.shields.io/badge/Revision-2.2-2EA44F?style=for-the-badge)]()
[![Layers](https://img.shields.io/badge/PCB-4--Layer%20%7C%20220×90%20mm-FF6F00?style=for-the-badge)]()
[![ERC](https://img.shields.io/badge/ERC-0%20Violations-brightgreen?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-TBD-lightgrey?style=for-the-badge)]()

[Overview](#-overview) •
[Board Previews](#-board-previews) •
[Architecture](#-system-architecture) •
[GPIO Pinout](#-raspberry-pi-5-gpio-mapping) •
[Specs](#-pcb-specifications) •
[Manufacturing](#-manufacturing--bring-up)

</div>

---

## 🚀 Overview

The **GOKU 2.0 Rover Baseboard** is a custom 4-layer carrier PCB engineered for the **HARS Project — GOKU Rover**. It replaces fragile point-to-point breadboard wiring with a single, mechanically sound **220 × 90 mm** platform that integrates:

- **3S Li-ion Wireless Charging** via a `CN3722` buck charger (~1.54 A) with `SMBJ18A` TVS input protection
- **Dual Regulated Power Rails** (`5V_PCB` via `LM2596S-5.0` and `3.3V_PCB` via `AMS1117-3.3`)
- **Isolated Raspberry Pi 5 Interface** with 40-pin GPIO routing, 10 kΩ motor boot pull-downs, and 1 kΩ IR series protection
- **L298N Motor Driver & 6× IR Sensor Array** with star-routed high-current power and dedicated mounting patterns

> [!NOTE]
> **Project Status:** Rev 2.2 hardware design is **ERC-clean (0 violations)** and currently undergoing final manufacturing and assembly validation.

---

## 🖼️ Board Previews

| Routed 4-Layer PCB | Component Placement |
| :---: | :---: |
| ![Routed PCB preview](GOKU2_routed_preview.png) | ![Component placement](GOKU2_placement.png) |

---

## ⚡ System Architecture

```text
┌──────────────────────────────────────────────────────────┐
│  15–18 V Wireless Receiver / Charger Input (J_WCHG1)     │
└────────────────────────────┬─────────────────────────────┘
                             │  SMBJ18A TVS Protection
                             ▼
                  ┌─────────────────────┐
                  │  CN3722 3S Charger  │  (~1.54 A, R_CS = 0.13 Ω)
                  └──────────┬──────────┘
                             │
                             ▼
          VBAT_RAW ◄──► [ 3S Li-ion Pack (XT60, J_BMS1) ]
                             │
                             ├──► 5 A Mini-Blade Fuse (F1)
                             ├──► Off-Board Power Switch (SW_PWR1)
                             ▼
             VBAT_SW (Star split at C_BULK1)
                ├──► L298N Motor Power (J_L298N_PWR1 VM)
                │
                └──► LM2596S-5.0 ──► 5V_PCB
                                       ├──► L298N Logic (+5V, 5V-EN jumper removed)
                                       └──► AMS1117-3.3 ──► 3.3V_PCB ──► 6× IR Sensors

┌──────────────────────────────────────────────────────────┐
│  Raspberry Pi 5 (Powered Separately — 8× GND Connected)  │
└──────────────────┬────────────────────────┬──────────────┘
                   │ 10 kΩ Pull-Downs       │ 1 kΩ Series Resistors
                   ▼                        ▲
         L298N Logic (6 Pins)       6× IR Sensors (J_IR1–J_IR6)
```

---

## 🧩 Hardware Subsystems

| Subsystem | Key Components | Purpose & Highlights |
| :--- | :--- | :--- |
| **Wireless Input & Protection** | `J_WCHG1`, `D_TVS1` (SMBJ18A) | 15–18 V DC input; clamps at 29.2 V max to protect CN3722 (30 V abs-max) |
| **3S Li-ion Buck Charger** | `U1` (CN3722 TSSOP-16), `Q1` (AO4407A), `D1`/`D2` (SS54), `L1` (33 µH), `R_CS1` (0.13 Ω 1 W) | 12.6 V 3S charging at ~1.54 A with MPPT divider and 0.1% feedback resistors |
| **Battery & Main Switch** | `J_BMS1` (XT60-M), `F1` (5 A 32 V), `SW_PWR1` ($\ge 6\text{ A}$ rocker) | High-current battery interface with overcurrent fuse and master power switch |
| **5 V Buck Regulator** | `U2` (LM2596S-5.0), `D3` (SS34), `L2` (33 µH), `C_OUT3` (220 µF low-ESR) | Generates `5V_PCB` for L298N logic and feeds the 3.3 V LDO |
| **3.3 V LDO Regulator** | `U3` (AMS1117-3.3), `C_01` (22 µF 10 V tantalum) | Clean `3.3V_PCB` rail dedicated to the 6× IR sensor array |
| **Raspberry Pi 5 Header** | `J_PI1` (2×20 shrouded), `R1`–`R6` (1 kΩ), `R_PD1`–`R_PD6` (10 kΩ) | Logic-only interface (Pi powered separately; pins 1, 2, 4, 17 NC) |
| **Motor Driver Interface** | `J_L298N_PWR1` (3-pin), `J_L298N_SIG1` (6-pin) | Dedicated `VM`/`GND`/`+5V` power header and `ENA`/`IN1`–`IN4`/`ENB` control |
| **IR Sensor Array** | `J_IR1`–`J_IR6` (3-pin headers) | Standardized pinout: Pin 1 = `3.3V_PCB`, Pin 2 = `GND`, Pin 3 = `SIG` |
| **Status LEDs** | `LED_CHG1`, `LED_FULL1`, `LED_5V1`, `LED_3V3` | Instant visual feedback for Charge (Red), Full (Green), 5 V (Green), and 3.3 V (Green) |

---

## 🔌 Raspberry Pi 5 GPIO Mapping

> [!IMPORTANT]
> The Raspberry Pi 5 is **powered independently**. `J_PI1` power pins (`1`, `2`, `4`, `17`) are intentionally left **No-Connect (NC)**, while all **8 GND pins** tie directly to the PCB ground plane.

### Motor Control (`J_L298N_SIG1`)
*Includes 10 kΩ pull-down resistors (`R_PD1`–`R_PD6`) to keep the motors safely disabled during Pi boot.*

| Signal | L298N Pin | Raspberry Pi GPIO | Header Pin (`J_PI1`) |
| :---: | :---: | :---: | :---: |
| `MOT_ENA` | 1 | `GPIO26` | 37 |
| `MOT_IN1` | 2 | `GPIO05` | 29 |
| `MOT_IN2` | 3 | `GPIO06` | 31 |
| `MOT_IN3` | 4 | `GPIO13` | 33 |
| `MOT_IN4` | 5 | `GPIO19` | 35 |
| `MOT_ENB` | 6 | `GPIO16` | 36 |

### IR Sensors (`J_IR1`–`J_IR6`)
*Each signal line is protected by a 1 kΩ series resistor (`R1`–`R6`).*

| Sensor | Net Name | Raspberry Pi GPIO | Header Pin (`J_PI1`) |
| :---: | :---: | :---: | :---: |
| **IR1** | `IR_1_SIG` | `GPIO17` | 11 |
| **IR2** | `IR_2_SIG` | `GPIO27` | 13 |
| **IR3** | `IR_3_SIG` | `GPIO22` | 15 |
| **IR4** | `IR_4_SIG` | `GPIO23` | 16 |
| **IR5** | `IR_5_SIG` | `GPIO24` | 18 |
| **IR6** | `IR_6_SIG` | `GPIO25` | 22 |

---

## 📐 PCB Specifications

| Parameter | Value |
| :--- | :--- |
| **Board Name** | GOKU 2.0 Rover Baseboard (Rev 2.2) |
| **Dimensions** | 220 × 90 mm |
| **Layer Stack** | 4-Layer PCB |
| **EDA Tool** | KiCad 10.0.3 |
| **ERC Status** | Passed — 0 violations (`GOKU2_Baseboard-erc.json`) |
| **Mounting Holes** | `H1`–`H4`: 4 × M2.5 (Pi 5, 58 × 49 mm) • `H5`–`H8`: 4 × M3 (L298N, 37 × 37 mm) |
| **Battery Connector** | XT60-M (`pin 2 = +` square end, `pin 1 = -` chamfered) |

---

## 📂 Repository Contents

<details>
<summary><b>Click to expand full file list</b></summary>

| File / Folder | Description |
| :--- | :--- |
| `GOKU2_Baseboard.kicad_sch` | Main KiCad schematic |
| `GOKU2_Baseboard.kicad_pcb` | 4-layer PCB layout |
| `GOKU2_Baseboard.kicad_pro` | KiCad project configuration |
| `GOKU2_Baseboard.kicad_sym` | Custom project symbol library (`CN3722`, etc.) |
| `sym-lib-table` | Project symbol library table |
| `GOKU2_Baseboard.kicad_dru` | Custom design rules |
| `GOKU2_Baseboard.csv` | Bill of Materials (BOM) |
| `GOKU2_Baseboard.net` | Exported KiCad netlist |
| `GOKU2_Baseboard-erc.json` | Electrical Rules Check report (0 violations) |
| `GOKU2_Baseboard_Rev2.2_draft.pdf` | Schematic reference PDF |
| `GOKU2_placement.png` | PCB component-placement preview |
| `GOKU2_routed_preview.png` | PCB routing preview |
| `reference/` | CN3722 datasheets and package references |
| `vector-drafts/` | Development drafts, placement trials, and intermediate schematics |

</details>

---

## 🛠️ Getting Started

1. Install **[KiCad 10](https://www.kicad.org/download/)** (10.0.3 or newer).
2. Clone the repository:
   ```bash
   git clone https://github.com/SaiVikramBalaji2004/GOKU_PCB.git
   cd GOKU_PCB
   ```
3. Open `GOKU2_Baseboard.kicad_pro` in KiCad.
4. Run **ERC** and **DRC** before generating fabrication outputs.

---

## 🏭 Manufacturing & Bring-Up

<details>
<summary><b>Pre-Fabrication & Assembly Checklist</b></summary>

- [ ] Confirm **220 × 90 mm** board outline and 4-layer stack-up with the fabricator
- [ ] Generate and inspect Gerber files, drill files, and pick-and-place data
- [ ] Verify `U1` (`CN3722`) footprint is **TSSOP-16** (4.4 × 5.0 mm, 0.65 mm pitch)
- [ ] Verify polarity of electrolytic/tantalum capacitors, `D_TVS1` (`SMBJ18A`), and Schottky diodes (`SS54`/`SS34`)
- [ ] Confirm `AMS1117-3.3` tab is connected to `VOUT` (`3.3V_PCB`) and **never ground**
- [ ] Verify XT60 (`J_BMS1`) and off-board switch (`SW_PWR1`) terminal polarity
- [ ] **Remove the `5V-EN` jumper** on the L298N module when supplying logic power from `5V_PCB`
- [ ] Verify high-current traces (`VBAT_SW` → L298N `VM`) and mounting-hole alignment (`H1`–`H8`)

</details>

> [!CAUTION]
> **Battery & High-Current Safety**
> - **Never** connect the 3S Li-ion battery backward; always use a BMS-protected, balanced pack.
> - Do not exceed input voltage limits (15–18 V nominal; CN3722 abs-max 30 V, clamped by `SMBJ18A`).
> - Always install the **5 A 32 V mini-blade fuse** (`F1`) and external power switch (`SW_PWR1`).
> - Disconnect power before soldering or modifying wiring.
> - Bring up the board on a **current-limited bench supply** before connecting the battery pack or motors.

---

## 🗺️ Roadmap

- [x] Complete 4-layer schematic & PCB layout (Rev 2.2)
- [x] Pass KiCad ERC with 0 violations
- [x] Document complete Raspberry Pi 5 GPIO & motor pin mappings
- [ ] Add dedicated test points for power rails (`VIN_CHG`, `VBAT_RAW`, `VBAT_SW`, `5V_PCB`, `3.3V_PCB`)
- [ ] Publish final Gerber and fabrication package
- [ ] Validate thermal & voltage stability under full motor load
- [ ] Add assembled board photos and measured runtime/charging benchmarks

---

## 👤 Author 

**Sai Vikram Balaji**  
*HARS Project — GOKU Rover*

