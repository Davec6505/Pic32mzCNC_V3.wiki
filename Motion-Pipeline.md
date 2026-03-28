# Motion Pipeline

This page describes the full path from incoming G‑code to physical motion.

---

## 1. G‑code Parser
- Converts text commands into structured motion requests
- Supports GRBL v1.1 command set
- Handles modal groups, units, coordinate modes

---

## 2. Motion Bridge
- Normalises commands
- Applies coordinate transforms
- Generates planner‑ready moves

---

## 3. Planner (Lookahead)
- Builds a queue of motion segments
- Applies junction deviation
- Computes S‑curve profiles
- Ensures smooth velocity transitions

---

## 4. Interpolator
- Converts S‑curve segments into per‑axis velocity targets
- Runs at 100 kHz
- Feeds the DDS engine

---

## 5. DDS Step Generator
- Independent accumulator per axis
- Produces precise STEP pulses
- Handles direction changes cleanly

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Motion Pipeline**.
