[← Back to Multi-Protocol Tester Field Manual](../../README.md)

# HDMI / DP Cable Tester Technical Reference (2-in-1 Type-C & Battery)

## 1. Device Overview
This board (**`HDMI/DP线检测板` / `DP/HDMI通断检测板`**) is a dedicated passive continuity tester for **HDMI** (Standard, Mini, Micro) and **DisplayPort** (Standard, Mini) cables. It features a 20-pin blue LED matrix (`01–20`), a green **Shield** indicator, and a red **Power** indicator.

- **2-in-1 Power (`TypeC+电池二合一`):** Can be powered either via the top-right **5V USB-C `供电` port** or its built-in battery, controlled by the bottom-center **`开关` (Power Switch)**.

> [!WARNING]  
> **ELECTRICAL SAFETY:** Disconnect both ends of the cable from any live source or display (PC, GPU, console, monitor, TV) before plugging into this tester. External voltage can damage the LED matrix or host device.

---

## 2. Physical PCB Topography (Top-Down View)

![HDMI / DP Tester Top-Down PCB Layout](assets/hdmi-dp-pcb-top-down.svg)

<details>
<summary>View actual HDMI / DP Tester hardware photos (clean &amp; labeled)</summary>

| Clean PCB Top View | Labeled Port Layout |
| :---: | :---: |
| ![Clean HDMI/DP PCB](assets/hdmi-dp-pcb-photo.jpg) | ![Labeled HDMI/DP PCB](assets/hdmi-dp-pcb-labeled.jpg) |

</details>

### Port Inventory & Supported Combinations
| Edge | Ports (Top-to-Bottom / Left-to-Right) |
| :--- | :--- |
| **Top** | `mini DP`, `供电` (5V USB-C Power) |
| **Left** | `Micro HDMI`, `mini HDMI`, `HDMI` (Full), `DP` (DisplayPort) |
| **Right** | `Micro HDMI`, `mini HDMI`, `HDMI` (Full), `DP` (DisplayPort) |
| **Bottom (Board)** | `Shield` (Green LED), `开关` (Power Switch), `Power` (Red LED) |

**Supported Cable Combinations:**
- **DisplayPort Family:** `DP ↔ DP`, `mini DP ↔ DP`
- **HDMI Family:** `HDMI ↔ HDMI`, `mini HDMI ↔ HDMI`, `mini HDMI ↔ mini HDMI`, `Micro HDMI ↔ HDMI`, `Micro HDMI ↔ mini HDMI`, `Micro HDMI ↔ Micro HDMI`

---

## 3. LED Legend & Pin 20 Rule

- 🔵 **Blue (Bright):** Conductor continuity (`01`–`20`)
- 🟢 **Green (Bright):** Outer braid/shell `Shield` continuity
- 🔴 **Red (Bright):** Board `Power` ON indicator
- ⚫ **OFF (Dark):** Pin open / not connected

> [!IMPORTANT]  
> **Why Pin `20` stays OFF (`⚫`):**  
> - **HDMI cables** only have **19 pins**, so LED `20` is always dark.  
> - **VESA-compliant DisplayPort (`DP` / `mini DP`) cables** intentionally leave **Pin `20` (`DP_PWR`, 3.3V)** unconnected end-to-end to prevent dangerous power back-feeding between two powered devices. If LED `20` lights up on a `DP ↔ DP` or `mini DP ↔ DP` cable, the cable violates VESA spec and may damage GPUs/monitors.

---

## 4. Visual Cable Connection & LED Layouts (By Cable Type)

### 4.1 Standard HDMI to HDMI Cable
![Standard HDMI to HDMI Diagram](assets/test-hdmi-hdmi.svg)

- **Connected Ports:** Left `HDMI` + Right `HDMI`
- **Expected Result (4K / Full-Pin):** Pins **`01–19`** = `🔵`, **`20`** = `⚫`, **`Shield`** = `🟢`, **`Power`** = `🔴`. *(1080P cables with omitted/shared pair shields leave pins `02, 05, 08, 11, 17` dark.)*

| Even Pin | Status | Status | Odd Pin |
| :---: | :---: | :---: | :---: |
| `02` | 🔵 | 🔵 | `01` |
| `04` | 🔵 | 🔵 | `03` |
| `06` | 🔵 | 🔵 | `05` |
| `08` | 🔵 | 🔵 | `07` |
| `10` | 🔵 | 🔵 | `09` |
| `12` | 🔵 | 🔵 | `11` |
| `14` | 🔵 | 🔵 | `13` |
| `16` | 🔵 | 🔵 | `15` |
| `18` | 🔵 | 🔵 | `17` |
| `20` | ⚫ | 🔵 | `19` |
| **Shield** | 🟢 | 🔴 | **Power** |

---

### 4.2 Mini HDMI to Standard HDMI Cable
![Mini HDMI to HDMI Diagram](assets/test-mini-hdmi-hdmi.svg)

- **Connected Ports:** Left `mini HDMI` + Right `HDMI`
- **Expected Result:** Pins **`01–19`** = `🔵`, **`20`** = `⚫`, **`Shield`** = `🟢`, **`Power`** = `🔴`.

| Even Pin | Status | Status | Odd Pin |
| :---: | :---: | :---: | :---: |
| `02` | 🔵 | 🔵 | `01` |
| `04` | 🔵 | 🔵 | `03` |
| `06` | 🔵 | 🔵 | `05` |
| `08` | 🔵 | 🔵 | `07` |
| `10` | 🔵 | 🔵 | `09` |
| `12` | 🔵 | 🔵 | `11` |
| `14` | 🔵 | 🔵 | `13` |
| `16` | 🔵 | 🔵 | `15` |
| `18` | 🔵 | 🔵 | `17` |
| `20` | ⚫ | 🔵 | `19` |
| **Shield** | 🟢 | 🔴 | **Power** |

---

### 4.3 Micro HDMI to Standard HDMI Cable
![Micro HDMI to HDMI Diagram](assets/test-micro-hdmi-hdmi.svg)

- **Connected Ports:** Left `Micro HDMI` + Right `HDMI`
- **Expected Result:** Pins **`01–19`** = `🔵`, **`20`** = `⚫`, **`Shield`** = `🟢`, **`Power`** = `🔴`.

| Even Pin | Status | Status | Odd Pin |
| :---: | :---: | :---: | :---: |
| `02` | 🔵 | 🔵 | `01` |
| `04` | 🔵 | 🔵 | `03` |
| `06` | 🔵 | 🔵 | `05` |
| `08` | 🔵 | 🔵 | `07` |
| `10` | 🔵 | 🔵 | `09` |
| `12` | 🔵 | 🔵 | `11` |
| `14` | 🔵 | 🔵 | `13` |
| `16` | 🔵 | 🔵 | `15` |
| `18` | 🔵 | 🔵 | `17` |
| `20` | ⚫ | 🔵 | `19` |
| **Shield** | 🟢 | 🔴 | **Power** |

---

### 4.4 DisplayPort (DP) to DP Cable
![DisplayPort to DisplayPort Diagram](assets/test-dp-dp.svg)

- **Connected Ports:** Left `DP` + Right `DP`
- **Expected Result:** Pins **`01–19`** = `🔵`, **`20` (`DP_PWR`)** = `⚫`, **`Shield`** = `🟢`, **`Power`** = `🔴`.

| Even Pin | Status | Status | Odd Pin |
| :---: | :---: | :---: | :---: |
| `02` | 🔵 | 🔵 | `01` |
| `04` | 🔵 | 🔵 | `03` |
| `06` | 🔵 | 🔵 | `05` |
| `08` | 🔵 | 🔵 | `07` |
| `10` | 🔵 | 🔵 | `09` |
| `12` | 🔵 | 🔵 | `11` |
| `14` | 🔵 | 🔵 | `13` |
| `16` | 🔵 | 🔵 | `15` |
| `18` | 🔵 | 🔵 | `17` |
| `20` | ⚫ | 🔵 | `19` |
| **Shield** | 🟢 | 🔴 | **Power** |

---

### 4.5 Mini DP to DisplayPort (DP) Cable
![Mini DP to DisplayPort Diagram](assets/test-mini-dp-dp.svg)

- **Connected Ports:** Top `mini DP` + Right `DP` (or Left `DP`)
- **Expected Result:** Pins **`01–19`** = `🔵`, **`20` (`DP_PWR`)** = `⚫`, **`Shield`** = `🟢`, **`Power`** = `🔴`.

| Even Pin | Status | Status | Odd Pin |
| :---: | :---: | :---: | :---: |
| `02` | 🔵 | 🔵 | `01` |
| `04` | 🔵 | 🔵 | `03` |
| `06` | 🔵 | 🔵 | `05` |
| `08` | 🔵 | 🔵 | `07` |
| `10` | 🔵 | 🔵 | `09` |
| `12` | 🔵 | 🔵 | `11` |
| `14` | 🔵 | 🔵 | `13` |
| `16` | 🔵 | 🔵 | `15` |
| `18` | 🔵 | 🔵 | `17` |
| `20` | ⚫ | 🔵 | `19` |
| **Shield** | 🟢 | 🔴 | **Power** |

---

## 5. Connector Pinout Definitions (19-Pin HDMI Family)

Use this table to trace an unlit LED (`01–19`) on HDMI, Mini HDMI, or Micro HDMI cables back to the exact signal:

| Pin | Standard HDMI (Type A) | Mini HDMI (Type C) | Micro HDMI (Type D) |
| :---: | :--- | :--- | :--- |
| **1** | TMDS Data2+ | TMDS Data2 Shield | HPD (Hot Plug Detect) |
| **2** | TMDS Data2 Shield | TMDS Data2+ | ARC / HEC (HDMI 1.4+) |
| **3** | TMDS Data2- | TMDS Data2- | TMDS Data2+ |
| **4** | TMDS Data1+ | TMDS Data1 Shield | TMDS Data2 Shield |
| **5** | TMDS Data1 Shield | TMDS Data1+ | TMDS Data2- |
| **6** | TMDS Data1- | TMDS Data1- | TMDS Data1+ |
| **7** | TMDS Data0+ | TMDS Data0 Shield | TMDS Data1 Shield |
| **8** | TMDS Data0 Shield | TMDS Data0+ | TMDS Data1- |
| **9** | TMDS Data0- | TMDS Data0- | TMDS Data0+ |
| **10** | TMDS Clock+ | TMDS Clock Shield | TMDS Data0 Shield |
| **11** | TMDS Clock Shield | TMDS Clock+ | TMDS Data0- |
| **12** | TMDS Clock- | TMDS Clock- | TMDS Clock+ |
| **13** | CEC (Device Control) | DDC / CEC Ground | TMDS Clock Shield |
| **14** | ARC / HEC (HDMI 1.4+) | CEC (Device Control) | TMDS Clock- |
| **15** | DDC SCL (I2C Clock) | DDC SCL (I2C Clock) | CEC (Device Control) |
| **16** | DDC SDA (I2C Data) | DDC SDA (I2C Data) | DDC / CEC Ground |
| **17** | DDC / CEC Ground | ARC / HEC | DDC SCL (I2C Clock) |
| **18** | +5V Power (≤50 mA) | +5V Power | DDC SDA (I2C Data) |
| **19** | HPD (Hot Plug Detect) | HPD (Hot Plug Detect) | +5V Power (≤50 mA) |
