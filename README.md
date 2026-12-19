# ESP32-S3 Health Smartwatch — 4-Layer Wearable PCB (Altium Designer)

[![CAD](https://img.shields.io/badge/CAD-Altium%20Designer%2026-A5915F?style=flat-square&logo=altiumdesigner)](hardware/altium/)
[![Revision](https://img.shields.io/badge/Hardware-Rev%201.0-2EA44F?style=flat-square)](hardware/altium/)
[![PCB](https://img.shields.io/badge/PCB-4--Layer%20%7C%20%C3%9842.9%20mm%20%7C%201.0%20mm-007EC6?style=flat-square)](docs/images/pcb_3d_top.jpg)
[![ERC](https://img.shields.io/badge/Schematic%20ERC-0%20Errors-brightgreen?style=flat-square)](docs/images/schematic_full.jpg)
[![Status](https://img.shields.io/badge/Stage-Placement%20Complete%20%7C%20Routing%20WIP-F59E0B?style=flat-square)](#project-status--roadmap)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

A compact, circular **4-layer mixed-signal health smartwatch PCB (`Ø42.9 mm`)** designed in **Altium Designer 26** around the **ESP32-S3-MINI-1-N4R2** (Wi-Fi + Bluetooth LE 5.0, 4 MB Flash + 2 MB Quad PSRAM).

Designed as a full end-to-end Electrical & Electronics Engineering hardware project targeting **JLCPCB 4-layer manufacturing rules** (`0.127 mm` clearance, `0.15 mm` signal traces, `0.20 / 0.40 mm` vias), the board integrates **skin-side optical PPG/SpO₂ (`MAXM86161`)**, **clinical-grade ±0.1 °C skin temperature sensing (`TMP117`)**, a **6-axis wearable IMU (`BMI270`)**, a **barometric altimeter (`BMP388`)**, **power-path Li-Po charging (`BQ25185`)**, a **ModelGauge fuel gauge (`MAX17048`)**, a **2 A buck-boost 3.3 V regulator (`TPS63802`)**, **LRA haptic feedback (`DRV2605L`)**, and dual **0.5 mm FPC interfaces** for a **1.28" 240×240 round TFT (`GC9A01`) + capacitive touch (`CST816S`)**.

> [!NOTE]
> **Current Design Stage (Rev 1.0):** The 6-block schematic (`0 ERC Errors`), 72-component 4-layer `Ø42.9 mm` circular placement, full 3D STEP mechanical verification, 4-layer RF antenna keep-out plane voids, and 3× `Ø1.3 mm` mounting holes are **complete**. Final 4-layer trace routing, perimeter Faraday GND via stitching, `0 DRC` sign-off, and JLCPCB Gerber/BOM/CPL release are currently in progress.

<p align="center">
  <img src="docs/images/pcb_3d_top.jpg" alt="ESP32-S3 Health Smartwatch — 3D Top Side Render" width="48%" />
  <img src="docs/images/pcb_3d_bottom.jpg" alt="ESP32-S3 Health Smartwatch — 3D Bottom (Skin Side) Render" width="48%" />
</p>

---

## Key Specifications

| Parameter | Specification |
| --- | --- |
| **MCU** | `ESP32-S3-MINI-1-N4R2` (Dual-Core LX7 @ 240 MHz, Wi-Fi + BLE 5.0, 4 MB Flash, **2 MB Quad PSRAM** for LVGL UI) |
| **Low-Power RTC Clock** | `ABS07-32.768KHZ-T` (`32.768 kHz`, $C_L = 12.5\text{ pF}$, `18 pF` C0G/NP0 load caps) |
| **Optical HR / SpO₂ (Skin Side)** | `MAXM86161EFD+T` (OLGA-14, integrated Green + Red + IR LEDs & photodiode, I²C `0x62`) |
| **Skin Temperature (Skin Side)** | `TMP117AIDRVR` (WSON-6, ±0.1 °C medical-grade accuracy, I²C `0x48`, thermally isolated from power stage) |
| **Motion & Altitude (Top Side)** | `BMI270` 6-axis wearable IMU (`0x68`, wrist-raise wake & step counter) + `BMP388` barometer/altimeter (`0x76`) |
| **Li-Po Charger & Power Path** | `BQ25185DLHR` (WSON-10, 1 A linear charger, Power Path `VSYS`, 25 V input OVP, 10 kΩ NTC thermal protection) |
| **Charge Configuration** | `R7 = 1.2 kΩ` ($I_{\text{CHG}} = 250\text{ mA}$, 1C for 250 mAh Li-Po) · `R5 = 18 kΩ` ($V_{\text{BAT}} = 4.2\text{ V}$, $I_{\text{LIM}} = 500\text{ mA}$) |
| **Battery Fuel Gauge** | `MAX17048G+T10` (TDFN-8, shunt-less ModelGauge SOC %, I²C `0x36`, low-battery `ALRT` interrupt) |
| **Main 3.3 V Regulator** | `TPS63802DLAR` 2 A Buck-Boost (`VSYS` 3.0–4.5 V → **`3.307 V`** via `511 kΩ / 91 kΩ`, `0.47 µH` `5.5 A` inductor, auto PFM/PWM) |
| **Display & Touch** | `FH12-12S-0.5SH(55)` 12-pin 0.5 mm FPC (`GC9A01` 4-wire native FSPI) + `DMG2302UK-7` PWM backlight + `68710614522` 6-pin FPC (`CST816S` on isolated `I2C1`) |
| **Haptics & UI** | `DRV2605LDGSR` LRA 0832 haptic driver (`0x5A`, `VSYS`-powered) + `EVQ-P7A01P` side tactile button (RC debounced) |
| **USB-C & ESD Protection** | `USB4105-GF-A` 16-pin USB-C (independent `5.1 kΩ` CC1/CC2) + `USBLC6-2SC6Y` ESD array (native USB programming/debug) |
| **Board Geometry & Stackup** | **Ø42.90 mm** circular 4-layer FR-4 (`1.0 mm` target): `L1 Top Signal` / `L2 Solid GND Plane` / `L3 3V3 Plane` / `L4 Bottom Signal` |
| **Mechanical Mounting** | 3× `Ø1.3 mm` NPTH holes (M1.2 micro-screws / alignment pins at 10:30, 1:30, 6:00) for rotation lock & USB-C/button strain relief |
| **Component Count** | **72 components** (18 active/special ICs & connectors, 22 resistors, 26 capacitors, 6 SMD test pads) |

---

## System Architecture & Key Engineering Decisions

1. **Power Integrity & Pulsed-Load Isolation:** High-current pulsed loads — `MAXM86161` optical LEDs (`VLED`) and `DRV2605L` LRA haptic driver (`VDD`) — are powered directly from the **`VSYS`** power-path rail (`3.0–4.5 V`) rather than `3V3`, keeping LED and motor current spikes off the sensitive MCU and sensor supply.
2. **Dual Isolated I²C Buses (Zero Address Collisions):**
   - **`I2C0` (`IO8` / `IO9`):** `MAX17048 (0x36)` · `TMP117 (0x48)` · `DRV2605L (0x5A)` · `MAXM86161 (0x62)` · `BMI270 (0x68)` · `BMP388 (0x76)`
   - **`I2C1` (`IO6` / `IO7`):** `CST816S (0x15)` — isolates capacitive touch traffic and display noise from biometric sensors.
3. **True 4-Layer RF Antenna Keep-Out:** Copper is physically voided under the `ESP32-S3-MINI-1` 2.4 GHz meander antenna across **all four layers** (`Keep-Out Layer` on `L1`/`L4`, negative plane voids on `L2 GND` and `L3 3V3`) extending cleanly to the circular board perimeter.
4. **Thermal Isolation for Skin Temperature:** `TMP117` (`U5`) is placed on the bottom/skin side at `(-9.5, -1.0 mm)` in the cool left quadrant — **> 15 mm away** from the `BQ25185` linear charger and `TPS63802` buck-boost stage — to prevent PCB self-heating from biasing the ±0.1 °C skin measurement.
5. **Deep-Sleep Wakeup & Native FSPI Mapping:** All wakeup interrupts (`BTN_USER`, `IMU_INT1`, `TP_INT`, `PPG_INT`) are mapped to ESP32-S3 **RTC GPIOs (`IO1`–`IO18`)** for deep-sleep wakeup, while the `GC9A01` display uses native **FSPI IOMUX pins (`IO10`–`IO12`)** for maximum DMA refresh speed.
6. **Manufacturability (No 0.4 mm DSBGA):** Replaced DSBGA/WLCSP charger options with the leadless WSON-10 `BQ25185DLHR` and leaded VSSOP-10 `DRV2605LDGSR`, ensuring clean fabrication on standard 4-layer JLCPCB rules (`0.20 / 0.40 mm` vias, no microvias/HDI required).

---

## Schematic Overview (6 Functional Blocks — 0 ERC Errors)

The schematic is organized into **6 cleanly framed functional blocks** on a single A2 Altium sheet with design equations, I²C address mapping, and a complete power-rail & net-label glossary:

<p align="center">
  <img src="docs/images/schematic_full.jpg" alt="ESP32-S3 Health Smartwatch — Full 6-Block Schematic" width="96%" />
</p>

<details>
<summary><strong>Click to expand individual schematic blocks (Blocks 1 – 6)</strong></summary>

| Block | Schematic View |
| --- | --- |
| **1. MCU & 32.768 kHz Clock** (`ESP32-S3-MINI-1-N4R2`, `ABS07`, RC Reset, Boot/UART TPs) | <img src="docs/images/sch_block1_mcu.jpg" width="600" /> |
| **2. USB-C, ESD & Side Button** (`USB4105-GF-A`, `USBLC6-2SC6Y`, 5.1 kΩ CC1/CC2, `EVQ-P7A01P`) | <img src="docs/images/sch_block2_usbc.jpg" width="600" /> |
| **3. Battery, Charger & Fuel Gauge** (`BQ25185DLHR`, `SM03B-SRSS-TB`, `MAX17048G+T10`) | <img src="docs/images/sch_block3_charger.png" width="600" /> |
| **4. 3.3 V Buck-Boost & Dual I²C Pull-Ups** (`TPS63802DLAR`, `0.47 µH`, `511k/91k` FB) | <img src="docs/images/sch_block4_buckboost.png" width="600" /> |
| **5. Biometric & Motion Sensors** (`MAXM86161`, `TMP117`, `BMI270`, `BMP388`) | <img src="docs/images/sch_block5_sensors.jpg" width="600" /> |
| **6. Display, Touch & Haptics** (`FH12-12S`, `68710614522`, `DMG2302UK-7`, `DRV2605LDGSR`) | <img src="docs/images/sch_block6_display.png" width="600" /> |

</details>

---

## PCB Layout, Placement Map & 4-Layer RF Verification

### 1:1 Millimeter EMC/EMI Placement Plan (Top & Bottom)

<p align="center">
  <img src="docs/images/pcb_placement_map.png" alt="ESP32-S3 Smartwatch — 1:1 mm Top & Bottom EMC/EMI Placement Map" width="96%" />
</p>

### Altium 2D Placement & Negative Internal Plane RF Cutouts (`L2 GND` & `L3 3V3`)

<p align="center">
  <img src="docs/images/pcb_2d_placement.jpg" alt="Altium 2D Ø42.9 mm Placement" width="32%" />
  <img src="docs/images/rf_keepout_gnd.jpg" alt="L2 GND Internal Plane RF Antenna Void" width="32%" />
  <img src="docs/images/rf_keepout_3v3.jpg" alt="L3 3V3 Internal Plane RF Antenna Void" width="32%" />
</p>

---

## Bill of Materials (Key Active & Special Components)

| Ref | MPN | Manufacturer | Package | Side | Function |
| --- | --- | --- | --- | --- | --- |
| `U1` | `ESP32-S3-MINI-1-N4R2` | Espressif | SMD Module (15.4×20.5 mm) | Top | Wi-Fi + BLE 5.0 MCU (4 MB Flash + 2 MB PSRAM) |
| `Y1` | `ABS07-32.768KHZ-T` | Abracon | SMD-2 (3.2×1.5 mm) | Top | 32.768 kHz RTC / BLE sleep crystal |
| `U4` | `MAXM86161EFD+T` | Analog Devices | OLGA-14 (2.9×4.3 mm) | **Bottom** | Optical HR / SpO₂ sensor (Green + Red + IR) |
| `U5` | `TMP117AIDRVR` | Texas Instruments | WSON-6 (2.0×2.0 mm) | **Bottom** | ±0.1 °C medical-grade skin temperature sensor |
| `U7` | `BMI270` | Bosch Sensortec | LGA-14 (2.5×3.0 mm) | Top | 6-axis wearable IMU (steps, wrist-raise wake) |
| `U9` | `BMP388` | Bosch Sensortec | LGA-10 (2.0×2.0 mm) | Top | Barometric pressure & altitude sensor |
| `U2` | `BQ25185DLHR` | Texas Instruments | WSON-10 (2.2×2.0 mm) | Top | 1 A Li-Po charger with Power Path & NTC |
| `U3` | `MAX17048G+T10` | Analog Devices | TDFN-8 (2.0×2.0 mm) | Top | 1-cell ModelGauge fuel gauge |
| `U6` | `TPS63802DLAR` | Texas Instruments | VSON-10 (2.3×1.4 mm) | Top | 2 A high-efficiency Buck-Boost (`3.3 V`) |
| `L1` | `DFE201612E-R47M=P2` | Murata (Toko) | 2016 (2.0×1.6 mm) | Top | `0.47 µH`, `5.5 A` $I_{\text{sat}}$ shielded power inductor |
| `U8` | `DRV2605LDGSR` | Texas Instruments | VSSOP-10 | Top | LRA 0832 haptic motor driver |
| `J1` | `USB4105-GF-A` | GCT | 16-pin SMD USB-C | Top | USB Type-C charging & native USB programming |
| `D1` | `USBLC6-2SC6Y` | STMicroelectronics | SOT-23-6 | Top | Low-capacitance USB D+/D− & VBUS ESD protection |
| `J3` | `FH12-12S-0.5SH(55)` | Hirose | 12-pin 0.5 mm FPC ZIF | Top | 1.28" Round TFT (`GC9A01`) SPI display connector |
| `J4` | `68710614522` | Würth Elektronik | 6-pin 0.5 mm FPC ZIF | Top | Capacitive touch (`CST816S`) I²C1 connector |
| `Q1` | `DMG2302UK-7` | Diodes Inc. | SOT-23 | Top | Low-side N-MOSFET for PWM display backlight |
| `J2` | `SM03B-SRSS-TB(LF)(SN)` | JST | JST-SH 3-pin 1.0 mm | Top | Li-Po battery connector (`VBAT`, `NTC`, `GND`) |
| `S1` | `EVQ-P7A01P` | Panasonic | Side-actuated SMD | Top | Side tactile wake/menu button |

---

## Project Status & Roadmap

- [x] System architecture, sensor selection & zero-collision dual-I²C bus design
- [x] Full 6-block Altium Designer 26 schematic (**0 ERC Errors**)
- [x] 4-layer `Ø42.9 mm` circular stackup & JLCPCB design rules setup
- [x] 72-component Top & Bottom (Skin-Side) placement + 3D STEP mechanical alignment
- [x] 4-layer RF antenna keep-out plane voids (`L1`–`L4`) & 3× `Ø1.3 mm` mounting holes
- [ ] Complete 4-layer routing (Power hot-loops, 90 Ω USB diff pair, FSPI, I²C0/I²C1)
- [ ] Perimeter Faraday GND via-stitching ring (`2.5 mm` pitch, $\approx \lambda_g / 25$ @ 2.4 GHz)
- [ ] Final `0 DRC` sign-off + JLCPCB Gerber, BOM & Pick-and-Place (CPL) release
- [ ] 3D enclosure (cover glass, mid-frame, optical PPG window & skin-temp back cover)

---

## Repository Structure

```text
ESP32-S3-Health-Smartwatch/
├── hardware/
│   └── altium/
│       ├── smartwatchesp32s3.PrjPcb     # Altium Designer 26 project file
│       ├── smartwatchsematik.SchDoc     # 6-block schematic (0 ERC errors)
│       ├── smartwatchpcb.PcbDoc         # 4-layer Ø42.9 mm circular PCB
│       ├── Passives.PcbLib              # IPC-7351B 0402/0603 footprints + 3D models
│       └── libs/                        # Portable .IntLib & .STEP libraries (18 parts)
├── docs/
│   └── images/                          # Schematic blocks, 2D/3D renders, RF cutouts & placement map
├── .gitignore
├── LICENSE                              # MIT License
└── README.md
```

---

## Disclaimer

> [!WARNING]
> This is an open-source **engineering prototype** developed for educational and portfolio purposes. It is **not a certified medical device** and must not be used for clinical diagnosis, patient monitoring, or safety-critical applications. Always independently verify schematics, footprints, power rails, and manufacturing outputs prior to fabrication.

---

## Author

**Hasan Berk Daşar** — Electrical & Electronics Engineering Student  
GitHub: [@hasanberkdasar](https://github.com/hasanberkdasar)
