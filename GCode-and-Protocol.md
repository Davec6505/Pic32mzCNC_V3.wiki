# G‑Code & Protocol Support

The controller is compatible with **GRBL v1.1**.

---

## Supported G‑Codes
- Linear moves (G0, G1)
- Arcs (G2, G3)
- Units (G20, G21)
- Coordinate modes (G90, G91)
- Work coordinate systems (G54–G59)
- Homing (G28, G30)
- Probing (G38.x)
- Tool length offsets (G43, G49)

---

## Real‑Time Commands
- `0x18` — Reset
- `!` — Feed hold
- `~` — Cycle start
- `?` — Status report
- `0x85` — Safety door

---

## Status Reports
- Position
- Buffer state
- Planner state
- Laser mode state
- Limit switch state

---

## System Commands
- `$H` — Homing
- `$$` — Settings dump
- `$X` — Unlock
- `$RST=*` — Reset settings

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → G‑Code & Protocol**.
