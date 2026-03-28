# Firmware Architecture

The firmware is divided into two execution domains:
1. **Real‑time domain** (100 kHz ISR)
2. **Main loop domain** (non‑real‑time)

This separation ensures deterministic motion while keeping the system responsive.

---

## Real‑Time Domain (ISR)
Runs at **100 kHz** using Timer 4.

Responsibilities:
- Interpolator execution
- DDS step generation
- Laser power scaling
- Motion state machine
- Feed hold / soft stop handling

This is the heart of the motion engine.

---

## Main Loop Domain
Runs cooperatively.

Responsibilities:
- G‑code parsing
- Planner lookahead
- S‑curve segment generation
- Status reporting
- Settings management
- Serial protocol handling

---

## Data Flow


---

## Modules
- **Parser** — GRBL‑compatible G‑code interpreter  
- **Planner** — Lookahead, junction deviation, S‑curve generation  
- **Interpolator** — Converts segments into per‑axis velocity profiles  
- **DDS Engine** — Generates precise step pulses  
- **Protocol Layer** — GRBL v1.1 real‑time interface  

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Firmware Architecture**.
