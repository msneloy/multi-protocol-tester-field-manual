# Multi-Protocol Cable & Hardware Tester Field Manual

A visual technical reference for passive LED continuity testers and POST debug cards—covering PCB layouts, signal definitions, expected LED matrices, and fault diagnosis.

> [!WARNING]  
> **ELECTRICAL SAFETY:**  
> - **Passive Cable Testers (`V2Pro`, `HDMI/DP`):** **DO NOT** connect a cable under test to a live host (PC, phone, charger, monitor, GPU, or switch).  
> - **Memory Tester:** **DO NOT** insert or remove DIMMs while holding `Test_SW`.  
> - **TL631 PRO Debug Card:** **Power off the motherboard completely** before inserting or removing the card or debug cables.

---

## 1. Select Your Tester Board

| Board | Top-Down Preview | Supported Interfaces | Power | Manual |
| :--- | :---: | :--- | :--- | :--- |
| **V2Pro Multi-Protocol Tester**<br>(`多功能数据线检测板 V2Pro`) | ![V2Pro PCB](boards/多功能数据线检测板V2Pro/assets/v2pro-pcb-top-down.svg) | USB-C, USB-A, Type-B, Micro 2.0/3.0, mini USB, Lightning, HDMI, mini HDMI, DP, RJ45 | 5V USB-C (`供电`) + Switch (`开关`) | **[Open V2Pro Manual →](boards/多功能数据线检测板V2Pro/README.md)** |
| **HDMI / DP Tester (2-in-1)**<br>(`HDMI/DP线检测板`) | ![HDMI/DP PCB](boards/HDMI-DP线检测板/assets/hdmi-dp-pcb-top-down.svg) | HDMI, mini HDMI, Micro HDMI, DP, mini DP | 5V USB-C (`供电`) + Battery (`开关`) | **[Open HDMI/DP Manual →](boards/HDMI-DP线检测板/README.md)** |
| **DDR3 / DDR4 / DDR5 Memory Tester**<br>(`DDR3-DDR4-DDR5 三合一内存测试仪`) | ![Memory Tester PCB](boards/DDR3-DDR4-DDR5三合一内存测试仪/assets/memory-tester-pcb-top-down.svg) | DDR3 UDIMM, DDR4 UDIMM, DDR5 UDIMM, DDR5 RDIMM | 5V USB-C (`TYPE-C PWR`) or CR2032 (`BAT PWR`) + `Test_SW` | **[Open Memory Tester Manual →](boards/DDR3-DDR4-DDR5三合一内存测试仪/README.md)** |
| **5th Gen TL631 PRO Debug Card**<br>(`第五代TL631PRO诊断卡`) | ![TL631 PRO PCB](boards/第五代TL631PRO诊断卡/assets/tl631-pro-pcb-top-down.svg) | PCI, PCIe x1 (Gigabyte), LPC1 (2.0mm / Mini PCIe / EC), LPC2 (2.54mm / COM_DEBUG / UART1 / JDP) | Host slot (`3VSB` / LPC / PCI / PCIe) | **[Open TL631 PRO Manual →](boards/第五代TL631PRO诊断卡/README.md)** |

---

## 2. Shared Signal Reference Table

| Signal | Typical Pin / Board | Meaning & Protocol Role |
| :--- | :--- | :--- |
| **`GND`** | `B12`, `B1`, `A1`, `A12` (V2Pro) / Pin 17 HDMI | **Ground Return:** Common 0V reference and return path for power and high-speed signals. |
| **`VBUS`** | `B9`, `B4`, `A4`, `A9` (V2Pro) | **USB Bus Power Rail:** Carries charging/bus power (5V nominal up to USB-PD). On genuine chipped Apple Lightning cables, `VBUS` stays **OFF/dim** due to the authentication/power-gating IC. |
| **`D+` / `D-`** | `B7/B6`, `A6/A7` (V2Pro) | **USB 2.0 Differential Data:** Carries USB 1.1/2.0 data (480 Mbps) and legacy charging negotiation. Dark on charging-only cables. |
| **`TX1+/-`, `TX2+/-`** | `A2/A3`, `B2/B3` (V2Pro) | **SuperSpeed Transmit Lanes 1 & 2:** High-speed differential pairs (5–20+ Gbps) for USB 3.x, USB4, Thunderbolt, and DP Alt Mode. |
| **`RX1+/-`, `RX2+/-`** | `B11/B10`, `A11/A10` (V2Pro) | **SuperSpeed Receive Lanes 1 & 2:** Companion high-speed receive differential pairs for Lane 1 and Lane 2. |
| **`CC1` / `CC2`** | `A5`, `B5` (V2Pro) | **Configuration Channel:** Detects Type-C plug orientation, negotiates USB-PD power, and communicates with E-Marker chips. |
| **`SBU1` / `SBU2`** | `A8`, `B8` (V2Pro) | **Sideband Use:** Low-speed auxiliary lines for DisplayPort Alt Mode `AUX` channel, Thunderbolt sideband, or USB4 management. |
| **`TMDS Data / Clock`** | Zone C `1–12` (V2Pro) / `01–12` (HDMI/DP) | **HDMI High-Speed Lanes:** Three differential TMDS data pairs (`Data0/1/2`) plus the TMDS clock pair and their pair shields. |
| **`CEC / ARC / DDC / HPD`** | Zone C `13–19` (V2Pro) / `13–19` (HDMI/DP) | **HDMI Control & Discovery:** Consumer Electronics Control (`CEC`), Audio Return Channel (`ARC`), I2C display EDID (`DDC SCL/SDA`), `+5V`, and Hot Plug Detect (`HPD`). |
| **`DP_PWR` (Pin 20)** | Pin `20` (HDMI/DP Tester) | **DisplayPort 3.3V Power Pin:** Should remain **OFF (`⚫`)** on VESA-compliant DP / mini-DP cables to avoid back-powering devices. |
| **`3VSB` / `RST`** | `EZ Debug` (`TL631 PRO`) | **Standby Power & Reset:** Confirms 3.3V standby rail (`3VSB`) and platform reset (`RST` active on PCI/PCIe slots). |
| **`CLK` / `FRAME` DP** | 7-Segment Dots (`TL631 PRO`) | **Bus Clock & Frame:** Left DP shows LPC/PCI clock (`CLK`); right DP shows `FRAME#` bus cycle activity. |
| **`Shield`** | Dedicated `Shield` LED | **Outer Braid / Drain Shield:** Verifies shell-to-shell continuity across the cable's outer shield. |
| **`Power`** | Dedicated `Power` LED | **Board Power Indicator:** Confirms the tester board itself is powered ON. |

---

## 3. Shared Quick Fault Diagnosis Guide

| Symptom on Board | Likely Fault / Condition |
| :--- | :--- |
| Only `GND`, `VBUS`, and `CC` lit on Type-C | **Charging-only Type-C cable** (no USB 2.0 `D+/D-` or SuperSpeed data lines). |
| `GND`, `VBUS`, `CC`, and `D+/D-` lit, but all Blue `TX/RX` lanes dark on Type-C | **USB 2.0 Type-C cable** (480 Mbps data + charging; no USB 3.x / DP Alt Mode). |
| One side (`A2/A3` or `B10/B11`) dark on a SuperSpeed Type-C cable | **Broken / open lane** in cable or connector; flip one plug 180° to confirm whether the fault follows the cable orientation. |
| Pins `2, 5, 8, 11, 17` dark on HDMI / Mini HDMI | **1080P-grade HDMI cable** (individual pair shields omitted or tied to outer shell) — or broken shield drains. |
| Pin `20` **lit (`🔵`)** on a DisplayPort (`DP` / `mini DP`) cable | **Non-VESA-compliant DP cable** with `DP_PWR` wired end-to-end; avoid using between two powered devices. |
| Any of `1–8` dark on RJ45 | **Open wire / bad crimp**; cable will fail Gigabit negotiation and drop to 100 Mbps (if pairs `1-2` and `3-6` remain intact) or fail link completely. |
| `Shield` LED dark on a cable marketed as shielded | **Broken shield drain wire** or unbonded metal connector shell. |
| Memory pin LED(s) **dark** while holding `Test_SW` | **Open circuit** on that pin (dirty gold finger, broken trace, or open resistor pack `排阻`); clean/re-seat and verify with a multimeter. |
| Memory pin LED(s) **extra-bright** while holding `Test_SW` | **Short circuit** on that pin's signal line; trace the printed pin number with a multimeter before powering the module in a PC. |
| Memory pin LED(s) **flickering** while holding `Test_SW` | **Intermittent / poor contact** on gold fingers or socket alignment; clean gold fingers gently and re-seat. |
| `TL631 PRO` shows `CLK` lit, `FRAME` dark, stuck `00` | **CPU not executing bus cycles:** verify CPU seating, Vcore/VCCSA rails, and BIOS SPI chip (or check Intel 1200/AM4 TPM exclusion). |
