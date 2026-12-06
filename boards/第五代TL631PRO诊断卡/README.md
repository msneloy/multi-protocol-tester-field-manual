[← Back to Multi-Protocol Tester Field Manual](../../README.md)

# 5th Gen TL631 PRO Multi-Purpose Debug Card Technical Reference

## 1. Device Overview
The **5th Gen TL631 PRO** (`第五代 TL631 PRO`, silkscreened *UEFI BIOS DEBUG ELF / Multi-Purpose Debug Card*) is a compact **78.0 mm × 51.8 mm** desktop and laptop POST code & EZ Debug diagnostic card. Compared to the 4th-gen TL611 PRO (`83.0 mm × 55.5 mm`), it relocates surface resistors and capacitors into hidden BGA-style driver modules (`VG060` & `VG8892`) alongside an **ITE IT8892E** bridge and **Actel ProASIC3 A3P060** FPGA, and adds serial debug protocol support (**ASUS `COM-DEBUG`**, **ASRock `UART1`**, **MSI `JDP`**, and **Biostar**).

> [!WARNING]  
> **PREREQUISITES & SLOT SAFETY:**  
> 1. **POST code cycling (`跑马`) requires the CPU to meet basic working conditions** (power, clock, and reset). This card displays fault codes to guide board-level repair—it is not a passive continuity tester.  
> 2. **NEVER insert the `PCI` edge connector into a `PCIe x16` graphics slot** — doing so shorts power rails and permanently burns the card.  
> 3. **PCIe x1 (`04`) ONLY supports Gigabyte (`技嘉`) motherboards without PCI slots.** On other brands, use a standard **PCI slot (`02`)** or an **LPC / UART / COM-DEBUG header (`01` / `03`)**.  
> 4. **Power off the system completely** before inserting or removing the card or connecting jumper/ribbon cables.

---

## 2. Hardware Specifications & Typical Kit Contents

| Item | Specification |
| :--- | :--- |
| **Card Revision** | 5th-Generation TL631 PRO (matte black PCB) |
| **Card Dimensions** | `78.0 mm × 51.8 mm` (`3.07 in × 2.05 in`) |
| **Core Logic / Bridge** | `Actel ProASIC3 A3P060` FPGA + `ITE IT8892E` PCIe-to-PCI bridge |
| **Driver Modules** | Dual hidden BGA driver modules (`VG060` / `VG8892`) |
| **Typical Full-Kit Contents** | 1 × TL631 PRO card, 1 × `MINI PCIE` conversion card, 1 × `A-DEBUG` adapter, 1 × `2.0 mm` module, 2 × `2.54 mm` modules, 4-pin `EC-DEBUG` cable, FFC ribbons (same/reverse + Apple FPC), multi-color DuPont jumper wires |

---

## 3. Physical PCB Topography & Numbered Callouts (`01`–`13`)

![5th Gen TL631 PRO Top-Down PCB Layout](assets/tl631-pro-pcb-top-down.svg)

| # | Interface / Indicator | Specification & Function |
| :---: | :--- | :--- |
| **`01`** | **`LPC1` (2.0 mm 10-pin)** | Shared high-speed channel for **2.0 mm small-pitch motherboard LPC headers** and the **2.0 expansion module** (`LPC3` connects to Mini PCIe adapter, `A-DEBUG`, ASUS laptop `DEBUG-CON`, `EC-DEBUG`, and Apple logic-board FPC). |
| **`02`** | **`PCI` Edge Connector** | Shared high-speed channel supporting **all standard desktop PCI slots**. Enables `RST` reset detection. |
| **`03`** | **`LPC2` (2.54 mm 10-pin)** | Shared high-speed channel for **2.54 mm standard-pitch LPC headers**, **ASUS `COM-DEBUG`**, **ASRock `UART1`**, **MSI `JDP`**, **Biostar**, and **Supermicro `SPI` (`PORT80`)**. |
| **`04`** | **`PCIE X1` Edge Connector** | Shared high-speed channel for **Gigabyte (`技嘉`) PCIe-only motherboards** (not supported by other brands). Enables `RST` reset detection. |
| **`05`** | **`3VSB` LED** | **3.3V Standby Power** indicator — verifies standby rail power is normal. |
| **`06`** | **`RST` LED** | **Reset Signal** indicator — checks motherboard reset behavior *(active only when plugged into `PCI` or `PCIE` slots)*. |
| **`07`** | **`CPU` LED** | **EZ Debug: CPU** — indicates whether the CPU initialization stage passes. |
| **`08`** | **`DRAM` LED** | **EZ Debug: Memory** — indicates whether DRAM initialization passes. |
| **`09`** | **`VGA` LED** | **EZ Debug: Graphics** — indicates whether GPU/VGA initialization passes. |
| **`10`** | **`PCH` LED** | **EZ Debug: Chipset** — indicates whether Southbridge/PCH initialization passes. |
| **`11`** | **Left Decimal Point (`DP`)** | **`CLK` Signal** indicator — blinks/lights when LPC/PCI clock activity is present. |
| **`12`** | **Right Decimal Point (`DP`)** | **`FRAME` Signal** indicator — indicates LPC/PCI bus `FRAME#` transaction activity. |
| **`13`** | **Mounting / Lanyard Eyelet** | Top eyelet (`绑绳/钥匙扣`) for retention or lanyard storage. |

---

## 4. Live POST Sequence, Indicator Matrix & Troubleshooting

![TL631 PRO Live Animated POST Sequence](assets/tl631-pro-animated-post.svg)

### 4.1 EZ Debug & Decimal-Point Interpretation
| Indicator | Normal Behavior | Fault / Troubleshooting Action |
| :--- | :--- | :--- |
| **`3VSB` (`05`)** | Steady ON | If **dark**: check PSU standby rail and motherboard `3VSB` regulator (or Pin-1 alignment on custom headers). |
| **`RST` (`06`)** | Pulses/clears during boot *(PCI/PCIe only)* | If **stuck ON or dark** on PCI/PCIe: check CPU power, Southbridge/PCH, clock generators, and reset circuit. |
| **`CLK DP` (`11`)** | Blinking / steady ON | If **dark**: missing 33 MHz PCI or 24–33 MHz LPC clock (`PCICLK` / `LCLK`). |
| **`FRAME DP` (`12`)** | Flickers during bus traffic | If **dark while `CLK` is present**: CPU is not issuing bus cycles; check CPU Vcore, BIOS/SPI flash, and CPU seating. |
| **`CPU` (`07`)** | Clears after CPU init | If **stuck ON**: check CPU socket pins for bends/damage, CPU power rails, clear CMOS, or test known-good CPU. |
| **`DRAM` (`08`)** | Clears after memory init | If **stuck ON**: inspect DIMM gold fingers for dust/oxidation, re-seat RAM, check DRAM power rails, clear CMOS, or swap module. |
| **`VGA` (`09`)** | Clears after GPU init | If **stuck ON**: clean/re-seat GPU gold fingers, check PCIe power connectors, clear CMOS, or test alternate GPU. |
| **`PCH` (`10`)** | Clears after chipset init | If **stuck ON**: check PCH power rails and look for shorts on PCH-attached I/O (USB, LAN, audio chips); clear CMOS. |
| **2-Digit `POST LED`** | Cycles hex codes (`00` → `19` → `55` → `d6` → `A2` → `FF`) | Stops at a code: look up the **BIOS vendor (AMI / Award / Phoenix / Insyde)** POST table for that hex code. |

### 4.2 EZ Debug LED Validity by Active Interface
Not every EZ Debug LED receives signals across every debug interface:

| Indicator | `PCI` | `PCIe x1` (Gigabyte) | `LPC` + `SPI` | `MINI PCIe` / `A-DEBUG` / `LPC3` | `EC` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`3VSB`** | Active | Active | Inactive | Inactive | Inactive |
| **`RST` / `MOBO`** | Active | Active | Inactive | Inactive | Inactive |
| **`CPU` / `DRAM` / `VGA` / `PCH`** | Active | Active | Active | Reference only | Inactive |
| **`CLK` Decimal Point** | Active (blinks) | Active (blinks) | Active (blinks) | Active (blinks) | Inactive |

---

## 5. Connection Architecture, Header Pinouts & Priority

![TL631 PRO Connection Architecture](assets/tl631-pro-connections.svg)

### 5.1 Interface Selection Priority
| System | Interface | Supported Boards / Slots | Recommended Priority |
| :--- | :--- | :--- | :--- |
| **Desktop** | **`PCI`** | All motherboards with a standard PCI slot | **1st:** Try `PCI` first |
| **Desktop** | **`LPC1`** (`2.0 mm`) | Small-pitch `2.0 mm` motherboard LPC headers | **2nd:** Use `LPC1` if no PCI slot |
| **Desktop** | **`LPC2`** (`2.54 mm`) | Large-pitch `2.54 mm` LPC, `COM_DEBUG`, `UART1`, `JDP_1`, `SPI` | **2nd:** Use `LPC2` if no PCI slot |
| **Desktop** | **`PCIE X1`** | Gigabyte PCI-less motherboards only | **3rd:** Gigabyte only if PCI/LPC unavailable |
| **Laptop** | **`EC` / `MINI PCIe`** | Compal, Quanta, Acer, Lenovo (with LPC/EC wired) | **1st:** `EC` or `MINI PCIe-LPC` |
| **Laptop** | **`A-DEBUG` / `LPC3`** | Apple logic boards (`A-DEBUG`), ASUS `DEBUG-CON` (`LPC3`) | **1st:** Dedicated brand adapter via `LPC1` |

---

### 5.2 Header Pinouts, Pin-1 Alignment & Slot Safety

![TL631 PRO Motherboard Header Pinouts and Pin-1 Rules](assets/tl631-pro-headers-pin1.svg)

| Brand / Platform | Header Silkscreen | TL631 PRO Port | Connection & Notes |
| :--- | :--- | :---: | :--- |
| **ASUS (New Serial)** | `COM_DEBUG` (`BATTERY / COM_DEBUG`) | `LPC2` | Direct plug-in or DuPont fly-wires (fly-wires not in base kit) |
| **ASRock (New Serial)** | `UART1` (4-pin / 8-pin) | `LPC2` | Direct plug-in or DuPont fly-wires |
| **MSI (New Serial)** | `JDP` / `JDP_1` | `LPC2` | Serial debug interface |
| **Biostar** | `LPC` / `DEBUG` | `LPC2` | 2.54 mm debug header |
| **Gigabyte** | `PCIE X1`, `DEBUG PORT` (`SYS_FAN2`), `TPM` (legacy) | `04` / `LPC1` / `LPC2` | Only brand supporting `PCIE X1` POST codes |
| **ASUS / ASRock (Legacy)** | `LPC_DEBUG`, `TPM`, `TPMS1`, `LPC1` | `LPC1` | 2.0 mm pitch (pre-Intel-1200 / pre-AM4) |
| **MSI / Lenovo / ECS** | `JTPM1`, `LPC1 DEBUG PORT`, `LDC` | `LPC1` / `LPC2` | Match Pin-1 triangle (`▲`) to 3-pin corner |
| **Supermicro** | `TPM / PORT80` (`SPI`) | `LPC2` | 2.54 mm 9/10-pin SPI Port 80 header |
| **Colorful / SOYO / Maxsun** | `DEBUG` (`2.0 mm`) / `JLPC` (`2.54 mm` 9/10-pin) | `LPC1` / `LPC2` | Standard Pin-1 alignment |
| **ONDA (`JP1`)** | `JP1` (`2.0 mm` 9-pin) | `LPC1` | **Exception:** Insert **reversed** to `JP1`, leaving the 10th pin overhanging open |
| **Foxconn** | — | Unsupported | Custom / non-standard header layout |

> [!CAUTION]  
> **Intel LGA1200 & AMD AM4 TPM Header Exclusion:**  
> On **Intel 1200** and **AM4** motherboards, standard TPM headers **do NOT carry POST codes**:  
> - **ASUS** 1200 / AM4: `TPM` header unsupported — use **`COM_DEBUG`**.  
> - **MSI** 1200 / AM4: `JTPM1` header unsupported — use **`JDP_1`**.  
> - **ASRock** 1200 / AM4: `SPI_TPM_J1` header unsupported — use **`UART1`**.

---

### 5.3 Laptop Adapters (`MINI PCIE`, `A-DEBUG`) & FFC Cable Orientation

![TL631 PRO Laptop Adapters and FFC Orientation](assets/tl631-pro-adapters-laptop.svg)

| Adapter / Cable | Usage & Pinout Details | Critical Rules |
| :--- | :--- | :--- |
| **`MINI PCIE` Conversion Card** | Supports **Compal (`仁宝`)**, **Quanta (`广达`)**, **Acer (`宏碁`)**, **Lenovo (`联想`)** laptops with LPC/EC wired to Mini PCIe. Includes `EC-DEBUG` 4-pin (`1: GND`, `2: EC CLK`, `3: EC DATA`, `4: VCC3`), `TL611 LPC2` pin header, `TL611 LPC3` FPC, solder pads (`AD0–AD3`, `VCC`, `GND`, `CLK`, `FR`), test points (`SMB DATA/CLK`, `WAKE`, `PCIE RST`, `GND`), and `MOBO_LED`. | Use **either** the pin header (`03`) **or** the FPC socket (`02`)—**never both simultaneously**, or signal buffering will corrupt POST codes. |
| **`A-DEBUG` Apple Adapter** | **Front:** `01` Free Positioning Socket + `02` FPC Front (`▲ Pin 1`).<br>**Back:** `03` Keyed Positioning Socket + `04` FPC Bottom (`▲ Pin 1`). | Verify Pin 1 from board schematic/measurement before inserting. **Reverse/forced insertion fractures the fine-pitch MacBook connector.** |
| **Same-Direction FFC** | Blue stiffener tabs on **both ends of the same face** (gold contacts on opposite face). | Used for `MINI PCIE` card, `A-DEBUG`, and ASUS laptops with back-facing Pin 1. |
| **Reverse-Direction FFC** | Blue tab and gold contacts on **opposite faces** at each end. | Used **only** for ASUS notebooks with front-facing Pin 1 `DEBUG-CON`. |

---

## 6. Common Practical Hookup Examples

| Setup | Card Port Used | Connection Method | Notes |
| :--- | :---: | :--- | :--- |
| **ASUS `COM-DEBUG` Direct** | `LPC2` | Plug `LPC2` straight onto motherboard `COM_DEBUG` header | Match Pin 1 orientation; displays POST (e.g. `55`) |
| **ASUS `COM-DEBUG` Fly-Wire** | `LPC2` | DuPont jumper wires from `LPC2` to `COM_DEBUG` | Use when clearance around PCIe slots blocks direct plug-in |
| **ASRock `UART1` Direct / Fly-Wire** | `LPC2` | Direct plug-in or DuPont jumper wires to `UART1` | Displays POST (e.g. `55`) |
| **Laptop Blue-Board `EC-DEBUG`** | `LPC1` | 4-pin `EC-DEBUG` ribbon → `2.0 mm` / `MINI PCIE` adapter → `LPC1` | Verify 4-pin order (`GND`, `EC CLK`, `EC DATA`, `VCC3`) |
| **Apple MacBook Logic Board** | `LPC1` | Apple board → `A-DEBUG` adapter → FFC ribbon → `2.0 mm` module (`LPC3`) → `LPC1` | Align Pin 1 carefully before powering on |
