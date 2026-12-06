[← Back to Multi-Protocol Tester Field Manual](../../README.md)

# Multi-Protocol Cable Tester Technical Reference — V2Pro

## 1. Device Overview
This device (**多功能数据线检测板 V2Pro**) is a passive visual continuity tester for multi-protocol data, display, and network cables. It uses a central color-coded LED matrix (**Zone B**, **Zone C**, **Zone A**) plus dedicated **Power** and **Shield** indicators to verify individual conductor and shielding continuity without needing a host computer.

> [!WARNING]  
> **ELECTRICAL SAFETY:** This is a passive continuity tester. **DO NOT** connect the opposite end of a cable under test to a live host (PC, phone, charger, monitor, or switch). Introducing external voltage into the test ports can permanently damage the tester board and/or the connected device. Power the tester *only* via the designated 5V **`供电` (Power) USB-C port** at the top-right corner, controlled by the **`开关` (Power Switch)** directly below it.

---

## 2. Physical PCB Topography (Top-Down View)
The diagram below reflects the physical port and LED matrix layout on the **V2Pro** PCB:

![V2Pro Top-Down PCB Layout](assets/v2pro-pcb-top-down.svg)

<details>
<summary>View actual V2Pro hardware reference photo</summary>

![V2Pro Hardware Reference Photo](assets/v2pro-pcb-photo.jpg)

</details>

### Port Inventory
| Edge | Ports (Top-to-Bottom / Left-to-Right) |
| :--- | :--- |
| **Top** | `HDMI` (Full), `DP` (DisplayPort), `mini HDMI`, `供电` (5V USB-C Power) + `开关` (Switch) |
| **Left** | `RJ45`, `Type B` (USB-B), `RJ45` |
| **Bottom** | `HDMI` (Full), `DP` (DisplayPort), `USB` (USB-A), `Type C` |
| **Right** | `Type C`, `Micro 2.0/3.0`, `Lightning`, `mini USB` |

---

## 3. LED Matrix Colors & Signal Reference

### LED Color Legend
- 🔴 **Red (Bright):** Power & Ground (`GND`, `VBUS`, `Power`)
- 🔵 **Blue (Bright):** High-speed differential lanes (`TX1/RX1`, `TX2/RX2`) and **Zone C (`1–19`)**
- 🟢 **Green (Bright):** USB 2.0 data (`D+`, `D-`)
- 🟡 **Yellow / Amber (Bright):** Configuration, Sideband & Shield (`CC1`, `CC2`, `SBU1`, `SBU2`, `Shield`)
- 🔸 **Dim / Micro-lit:** Attenuated continuity (e.g., through an active/authentication chip)
- ⚫ **OFF (Dark):** Open circuit / pin not present in cable

For full definitions of `VBUS`, `TX/RX`, `CC`, `SBU`, `D+/D-`, and `Shield`, see the shared [Signal Reference Table](../../README.md#2-shared-signal-reference-table).

---

## 4. Visual Cable Connection & LED Layouts (By Cable Type)

Each subsection below shows **which physical ports to connect** (in the diagram) alongside the **pin-by-pin LED status table**.

### 4.1 Type-C to Type-C (Full-Function USB 3.x / USB4 / Thunderbolt)
![Type-C Full Function Diagram](assets/test-typec-full.svg)

- **Connected Ports:** Right `Type C` + Bottom `Type C`
- **Expected Result:** All 24 LEDs across **Zone B** (`B12–B1`) and **Zone A** (`A1–A12`) illuminate in their functional colors, plus **`Shield` (`🟡`)**. **Zone C remains dark.**

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | 🔴 | — | — | — | — | 🔴 | A1 | GND |
| RX1+ | B11 | 🔵 | 1 | ⚫ | ⚫ | 2 | 🔵 | A2 | TX1+ |
| RX1- | B10 | 🔵 | 3 | ⚫ | ⚫ | 4 | 🔵 | A3 | TX1- |
| VBUS | B9 | 🔴 | 5 | ⚫ | ⚫ | 6 | 🔴 | A4 | VBUS |
| SBU2 | B8 | 🟡 | 7 | ⚫ | ⚫ | 8 | 🟡 | A5 | CC1 |
| D- | B7 | 🟢 | 9 | ⚫ | ⚫ | 10 | 🟢 | A6 | D+ |
| D+ | B6 | 🟢 | 11 | ⚫ | ⚫ | 12 | 🟢 | A7 | D- |
| CC2 | B5 | 🟡 | 13 | ⚫ | ⚫ | 14 | 🟡 | A8 | SBU1 |
| VBUS | B4 | 🔴 | 15 | ⚫ | ⚫ | 16 | 🔴 | A9 | VBUS |
| TX2- | B3 | 🔵 | 17 | ⚫ | ⚫ | 18 | 🔵 | A10 | RX2- |
| TX2+ | B2 | 🔵 | 19 | ⚫ | — | — | 🔵 | A11 | RX2+ |
| GND | B1 | 🔴 | — | — | — | — | 🔴 | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.2 Type-C to Apple Lightning (Original / With Authentication Chip)
![Type-C to Original Lightning Diagram](assets/test-lightning-original.svg)

- **Connected Ports:** Right `Lightning` + Bottom `Type C`
- **Expected Result:** `GND` (`B12`, `B1`, `A1`, `A12`) = `🔴`, `D+`/`D-` (`A6`, `A7`) = `🟢`, `CC1` (`A5`) = `🔸` (micro-lit), and `Shield` = `🟡`. Due to the genuine authentication chip (`有芯片`), **`VBUS` (`B9`, `B4`, `A4`, `A9`) stay dark/dim**.

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | 🔴 | — | — | — | — | 🔴 | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | ⚫ | ⚫ | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | ⚫ | ⚫ | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | ⚫ | ⚫ | 6 | ⚫ | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | ⚫ | ⚫ | 8 | 🔸 | A5 | CC1 |
| D- | B7 | ⚫ | 9 | ⚫ | ⚫ | 10 | 🟢 | A6 | D+ |
| D+ | B6 | ⚫ | 11 | ⚫ | ⚫ | 12 | 🟢 | A7 | D- |
| CC2 | B5 | ⚫ | 13 | ⚫ | ⚫ | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | ⚫ | ⚫ | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | ⚫ | ⚫ | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | ⚫ | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | 🔴 | — | — | — | — | 🔴 | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.3 USB-A to Type-C / Non-Original Apple Cable (No Limiting Chip)
![USB-A to Type-C Non-Original Diagram](assets/test-usba-non-original.svg)

- **Connected Ports:** Bottom `USB-A` + Right `Type C` (or `Lightning`)
- **Expected Result:** Zone B and Zone C stay dark. Only **Zone A** `A1 (GND)` `🔴`, `A4 (VBUS)` `🔴`, `A6 (D+)` `🟢`, `A7 (D-)` `🟢`, and **`Shield` (`🟡`)** illuminate. Unlike chipped original Apple cables, `A4 (VBUS)` lights brightly.

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | ⚫ | — | — | — | — | 🔴 | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | ⚫ | ⚫ | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | ⚫ | ⚫ | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | ⚫ | ⚫ | 6 | 🔴 | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | ⚫ | ⚫ | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | ⚫ | ⚫ | 10 | 🟢 | A6 | D+ |
| D+ | B6 | ⚫ | 11 | ⚫ | ⚫ | 12 | 🟢 | A7 | D- |
| CC2 | B5 | ⚫ | 13 | ⚫ | ⚫ | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | ⚫ | ⚫ | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | ⚫ | ⚫ | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | ⚫ | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.4 USB-A to Micro USB 3.0 (External Hard Drive Cable)
![USB-A to Micro USB 3.0 Diagram](assets/test-micro30.svg)

- **Connected Ports:** Bottom `USB-A` + Right `Micro 2.0/3.0`
- **Expected Result:** **Zone B** lights `B12 (GND)` `🔴` and `B11/B10 (RX1+/-)` `🔵`; **Zone A** lights `A1 (GND)` `🔴`, `A2/A3 (TX1+/-)` `🔵`, `A4 (VBUS)` `🔴`, and `A6/A7 (D+/D-)` `🟢`. **Zone C stays dark** (`Shield` lights `🟡` only if shell-bonded).

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | 🔴 | — | — | — | — | 🔴 | A1 | GND |
| RX1+ | B11 | 🔵 | 1 | ⚫ | ⚫ | 2 | 🔵 | A2 | TX1+ |
| RX1- | B10 | 🔵 | 3 | ⚫ | ⚫ | 4 | 🔵 | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | ⚫ | ⚫ | 6 | 🔴 | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | ⚫ | ⚫ | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | ⚫ | ⚫ | 10 | 🟢 | A6 | D+ |
| D+ | B6 | ⚫ | 11 | ⚫ | ⚫ | 12 | 🟢 | A7 | D- |
| CC2 | B5 | ⚫ | 13 | ⚫ | ⚫ | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | ⚫ | ⚫ | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | ⚫ | ⚫ | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | ⚫ | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | ⚫ | — | **Shield*** |

*\*`Shield` illuminates 🟡 if the cable's outer drain/shield connects both connector shells.*

---

### 4.5 Standard HDMI Cable (4K & Above Supported)
![Standard HDMI 4K Diagram](assets/test-hdmi-4k.svg)

- **Connected Ports:** Top `HDMI` + Bottom `HDMI`
- **Expected Result:** All **19 LEDs in Zone C (`1–19`)** light `🔵`, and **`Shield`** lights `🟡`. Zone B and Zone A pin LEDs remain dark.

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | ⚫ | — | — | — | — | ⚫ | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | 🔵 | 🔵 | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | 🔵 | 🔵 | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | 🔵 | 🔵 | 6 | ⚫ | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | 🔵 | 🔵 | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | 🔵 | 🔵 | 10 | ⚫ | A6 | D+ |
| D+ | B6 | ⚫ | 11 | 🔵 | 🔵 | 12 | ⚫ | A7 | D- |
| CC2 | B5 | ⚫ | 13 | 🔵 | 🔵 | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | 🔵 | 🔵 | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | 🔵 | 🔵 | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | 🔵 | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.6 Mini HDMI Cable (4K Supported)
![Mini HDMI 4K Diagram](assets/test-mini-hdmi-4k.svg)

- **Connected Ports:** Top `HDMI` + Top `mini HDMI`
- **Expected Result:** All **19 LEDs in Zone C (`1–19`)** light `🔵`, and **`Shield`** lights `🟡`. Zone B and Zone A pin LEDs remain dark.

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | ⚫ | — | — | — | — | ⚫ | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | 🔵 | 🔵 | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | 🔵 | 🔵 | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | 🔵 | 🔵 | 6 | ⚫ | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | 🔵 | 🔵 | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | 🔵 | 🔵 | 10 | ⚫ | A6 | D+ |
| D+ | B6 | ⚫ | 11 | 🔵 | 🔵 | 12 | ⚫ | A7 | D- |
| CC2 | B5 | ⚫ | 13 | 🔵 | 🔵 | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | 🔵 | 🔵 | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | 🔵 | 🔵 | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | 🔵 | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.7 HDMI / Mini HDMI Cable (1080P — Shield Pins Omitted)
![HDMI 1080P Diagram](assets/test-hdmi-1080p.svg)

- **Connected Ports:** Top `HDMI` + Top `mini HDMI` (or Top `HDMI` + Bottom `HDMI` for full-size 1080P cables)
- **Expected Result:** Zone C pins `1, 3, 4, 6, 7, 9, 10, 12, 13, 14, 15, 16, 18, 19` light `🔵`, **`Shield`** lights `🟡`, and individual pair-shield pins **`2, 5, 8, 11, 17` remain dark (`⚫`)**.

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | ⚫ | — | — | — | — | ⚫ | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | 🔵 | ⚫ | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | 🔵 | 🔵 | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | ⚫ | 🔵 | 6 | ⚫ | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | 🔵 | ⚫ | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | 🔵 | 🔵 | 10 | ⚫ | A6 | D+ |
| D+ | B6 | ⚫ | 11 | ⚫ | 🔵 | 12 | ⚫ | A7 | D- |
| CC2 | B5 | ⚫ | 13 | 🔵 | 🔵 | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | 🔵 | 🔵 | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | ⚫ | 🔵 | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | 🔵 | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.8 DisplayPort (DP) Cable (4K & Above Supported)
![DisplayPort 4K Diagram](assets/test-dp-4k.svg)

- **Connected Ports:** Top `DP` + Bottom `DP`
- **Expected Result:** All **19 LEDs in Zone C (`1–19`)** light `🔵`, and **`Shield`** lights `🟡`. Zone B and Zone A pin LEDs remain dark.

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | ⚫ | — | — | — | — | ⚫ | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | 🔵 | 🔵 | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | 🔵 | 🔵 | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | 🔵 | 🔵 | 6 | ⚫ | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | 🔵 | 🔵 | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | 🔵 | 🔵 | 10 | ⚫ | A6 | D+ |
| D+ | B6 | ⚫ | 11 | 🔵 | 🔵 | 12 | ⚫ | A7 | D- |
| CC2 | B5 | ⚫ | 13 | 🔵 | 🔵 | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | 🔵 | 🔵 | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | 🔵 | 🔵 | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | 🔵 | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield** |

---

### 4.9 RJ45 Ethernet Cable (Gigabit)
![RJ45 Gigabit Ethernet Diagram](assets/test-rj45-gigabit.svg)

- **Connected Ports:** Left Top `RJ45` + Left Bottom `RJ45`
- **Expected Result:** **Zone C pins `1–8`** light `🔵` (all 4 twisted pairs connected), while `9–19`, Zone B, and Zone A pin LEDs stay dark. **`Shield`** lights `🟡` for shielded cables (STP/FTP) and stays `⚫` for unshielded cables (UTP).

| Signal | Pin | Zone B | Zone C (Odd) | C-L | C-R | Zone C (Even) | Zone A | Pin | Signal |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GND | B12 | ⚫ | — | — | — | — | ⚫ | A1 | GND |
| RX1+ | B11 | ⚫ | 1 | 🔵 | 🔵 | 2 | ⚫ | A2 | TX1+ |
| RX1- | B10 | ⚫ | 3 | 🔵 | 🔵 | 4 | ⚫ | A3 | TX1- |
| VBUS | B9 | ⚫ | 5 | 🔵 | 🔵 | 6 | ⚫ | A4 | VBUS |
| SBU2 | B8 | ⚫ | 7 | 🔵 | 🔵 | 8 | ⚫ | A5 | CC1 |
| D- | B7 | ⚫ | 9 | ⚫ | ⚫ | 10 | ⚫ | A6 | D+ |
| D+ | B6 | ⚫ | 11 | ⚫ | ⚫ | 12 | ⚫ | A7 | D- |
| CC2 | B5 | ⚫ | 13 | ⚫ | ⚫ | 14 | ⚫ | A8 | SBU1 |
| VBUS | B4 | ⚫ | 15 | ⚫ | ⚫ | 16 | ⚫ | A9 | VBUS |
| TX2- | B3 | ⚫ | 17 | ⚫ | ⚫ | 18 | ⚫ | A10 | RX2- |
| TX2+ | B2 | ⚫ | 19 | ⚫ | — | — | ⚫ | A11 | RX2+ |
| GND | B1 | ⚫ | — | — | — | — | ⚫ | A12 | GND |
| **Power** | — | ⚫ | — | — | — | — | 🟡 | — | **Shield*** |

*\*`Shield` is 🟡 on shielded (STP/FTP) Ethernet cables and ⚫ on unshielded (UTP) cables.*
