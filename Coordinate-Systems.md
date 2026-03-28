# Coordinate Systems & Kinematics

The controller supports full GRBL‑style coordinate management.

---

## Machine Coordinates
- Absolute reference frame
- Used internally for all motion

---

## Work Coordinates (G54–G59)
- User‑defined offsets
- Applied on top of machine coordinates

---

## G92 Offset
- Temporary shift
- Cleared on reset

---

## Tool Length Offset (TLO)
- Applied in Z
- Supports G43 and G49

---

## Transform Flow

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Coordinate Systems**.
