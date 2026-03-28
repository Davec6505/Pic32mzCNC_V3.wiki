# Interpolator & DDS Step Generator

This is the real‑time core of the controller.

---

## Interpolator (100 kHz)
- Executes S‑curve segments
- Computes per‑axis velocity targets
- Handles feed hold, soft stop, overrides
- Updates DDS accumulators

---

## DDS Step Generator
Each axis has:
- 32‑bit accumulator
- Velocity term added each tick
- Overflow → STEP pulse
- Sign → DIR output

This ensures extremely smooth motion.

---

## Penultimate‑Tick Flush
Ensures no residual motion remains at segment boundaries.

---

## Laser Scaling
In laser mode:
- Power scales with velocity
- Ensures consistent burn depth

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Interpolator & DDS**.
