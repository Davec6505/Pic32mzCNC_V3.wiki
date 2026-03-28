# Homing, Limits & Safety

The controller implements a robust homing and safety system.

---

## Limit Switches
- Per‑axis inputs
- Debounced in firmware
- Trigger hard limits

---

## Homing Cycle
Default order:
1. Z  
2. Y  
3. X  
4. A  

Each axis:
- Fast seek
- Pull‑off
- Slow seek
- Final pull‑off

---

## Soft Limits
- Prevent motion outside machine bounds
- Enabled via settings

---

## Alarms
- Hard limit
- Homing failure
- Probe failure
- EEPROM error
- Safety door

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Homing & Safety**.
