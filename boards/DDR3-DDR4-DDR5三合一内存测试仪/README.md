[← Back to Multi-Protocol Tester Field Manual](../../README.md)

# DDR3 / DDR4 / DDR5 Memory Tester Technical Reference

## 1. Device Overview
This board (**`DDR3-DDR4-DDR5 三合一内存测试仪`**) is a passive visual continuity fault-finder for desktop **DDR3**, **DDR4**, and **DDR5 UDIMM** plus server **DDR5 RDIMM** memory modules. Each DIMM slot is paired with a pin-numbered SMD LED matrix that traces signal-line continuity across the gold fingers, resistor packs (`排阻`), PCB traces, and DRAM pins.

> [!WARNING]  
> **COMPATIBILITY & SCOPE:** This board tests **desktop UDIMM** (DDR3, DDR4, DDR5) and **server DDR5 RDIMM** modules only. Laptop **SO-DIMM** modules are not compatible, and specialized ECC modules have only partial compatibility. This is a hardware continuity tester—not a live motherboard POST or functional memory stress test.

---

## 2. Physical PCB Topography (Top-Down View)

![DDR3 / DDR4 / DDR5 Memory Tester Top-Down PCB Layout](assets/memory-tester-pcb-top-down.svg)

### Slot & Control Inventory
| Position (Top → Bottom) | Component / Slot | Details |
| :--- | :--- | :--- |
| **Top-Left Edge** | `5V USB-C` Port | External 5V power input (no host PC required) |
| **Left Edge** | `CR2032` Holder (`BAT`) | Optional 3.3V / 3.6V coin-cell battery holder (`+` facing up; battery not included) |
| **Top-Right Edge** | `Test_SW` Pushbutton | Momentary test button — **press and hold** while reading the LEDs |
| **Top-Right Edge** | `TYPE-C PWR` ↔ `BAT PWR` | Power-source slide selector (up = USB-C power; down = CR2032 battery) |
| **Slot 1 (Black)** | `DDR5 RDIMM` | 288-pin Server RDIMM (LED bank above slot) |
| **Slot 2 (Black)** | `DDR5 UDIMM` | 288-pin Desktop UDIMM (LED bank above slot) |
| **Slot 3 (Blue)** | `DDR4 UDIMM` | 288-pin Desktop UDIMM (LED bank above slot) |
| **Slot 4 (Black)** | `DDR3 UDIMM` | 240-pin Desktop UDIMM (LED bank below slot) |

---

## 3. Power Setup & Test Procedure

1. **Power off / select source:** Never insert or remove a DIMM module while pressing `Test_SW`. Slide the power selector to match your source:
   - **`TYPE-C PWR` (Up):** Connect a 5V USB-C cable to the top-left USB-C port.
   - **`BAT PWR` (Down):** Install a 3.3V / 3.6V `CR2032` coin battery into the `BAT` holder.
2. **Seat the module:** Align the DIMM notch with the matching slot (`DDR5 RDIMM`, `DDR5 UDIMM`, `DDR4 UDIMM`, or `DDR3 UDIMM`) and press evenly until both side latches lock.
3. **Run the scan:** **Press and hold `Test_SW`** and inspect every LED in that slot's bank.
4. **Release & inspect:** Release `Test_SW` before unlocking the latches to remove the module. If results seem inconsistent, re-seat once and retest.

---

## 4. Visual LED Patterns & Fault States

### 4.1 Normal Continuity (Pass)
![Memory Tester Pass Pattern](assets/test-pass-normal.svg)

- **Expected Result:** Every LED in the installed slot's bank illuminates **uniformly at the same brightness**. This indicates the module's data lines have no obvious open or short circuits.

---

### 4.2 Fault States (Short, Open & Intermittent Contact)
![Memory Tester Fault States](assets/test-fault-states.svg)

| LED Observation | Fault Type | Likely Cause | Next Step |
| :--- | :--- | :--- | :--- |
| **Uniform brightness** across all pin LEDs | **Pass** | Signal paths show normal continuity | If system instability persists, test DRAM ICs with Memtest86+ / motherboard substitution |
| **Extra-bright** LED(s) (`特特亮`) | **Short circuit** | Shorted DRAM ball/pin, bridged trace, or failed resistor pack (`排阻`) | Note the pin number printed beside the LED and probe with a multimeter |
| **Dark / OFF** LED(s) | **Open circuit** | Dirty/oxidized gold finger, broken PCB trace, missing pad, or open resistor pack (`排阻`) | Clean gold fingers carefully (no abrasives), re-seat, and retest; probe pin with multimeter if still dark |
| **Flickering** LED(s) (`闪烁`) | **Poor / intermittent contact** | Tarnished gold fingers, debris in socket, or loose seating | Re-seat and clean gold fingers; avoid using if instability persists across re-seats |

---

## 5. Tracing Faults & Known Limitations

- **Pin-Number Tracing:** Each LED position has a pin number silkscreened alongside it (e.g., `125`, `130`, `135`, `140`, `144`, `260–288`). Use the number next to a dark or extra-bright LED to locate the exact gold finger, then use a **multimeter** to verify whether the fault is a damaged **resistor pack (`排阻`)**, a **broken PCB trace**, or an internal **DRAM chip (`颗粒`)** defect.
- **No Built-in Fault Code Lookup:** This board indicates *which pin* has a continuity anomaly—it does **not** pinpoint the exact faulty DRAM IC or measure exact resistance/capacitance.
- **Not a Functional Stress Test:** Passing all continuity LEDs does not rule out timing errors, refresh/retention degradation, thermal instability, or weak DRAM dies; always confirm with software memory testing on a known-good motherboard.
