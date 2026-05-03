# Hardware Architecture

This page summarises the hardware platform used by the Pic32mzCNC_V3 controller.
For full details, see Chapters 2.1–2.7 of the firmware book.

---

## MCU Overview
- **PIC32MZ2048EFH100**
- 200 MHz core clock
- 2 MB flash, 512 KB RAM
- High‑resolution timers
- Fast interrupt response
- Multiple SPI/UART/I²C peripherals

---

## Clocking
- System clock derived from PLL
- Timer 4 → 100 kHz interpolator ISR
- Timer 6 → 10 kHz planner tick

---

## GPIO & Axis Mapping
Each axis uses:
- STEP (output)
- DIR (output)
- ENABLE (shared)
- LIMIT (input)
- HOMING input (shared with limit)

A summary table can be added here if desired.

---

## Power Domains
- 3.3 V logic
- 5 V auxiliary
- External motor power (typically 24 V)

---

## Stepper Driver Interface
- Compatible with TMC5160, DRV8825, A4988, etc.
- Shared enable pin for all drivers
- Independent STEP/DIR per axis
- **Runtime driver selection** — each axis independently assigned via `$260–$263` without firmware rebuild
  - `1` = TMC5160 (SPI2 configuration + diagnostics)
  - `2` = DRV8825 / step‑dir only (default)
- TMC5160 uses SPI2 with separate CS GPIO per axis
- Board capability gated at compile time by `HAS_TMC5160_AXIS` in `common.h`

---

## Safety Inputs
- Limit switches
- E‑stop
- Door interlock (optional)

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Hardware Architecture** for:
- Full pin maps  
- Timer configuration  
- Peripheral usage  
- Electrical design notes  
