# Spindle & Laser Control

The controller supports both spindle PWM and laser mode.

---

## Spindle Control
- M3/M4/M5
- S‑word sets PWM duty
- OC8 used for PWM generation

---

## Laser Mode
- Enabled via settings
- Power scales with velocity
- Ensures consistent burn intensity
- Overrides behave differently than spindle mode

---

## Behaviour During Feed Hold
- Spindle: continues running
- Laser: power drops to zero immediately

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Spindle & Laser**.
