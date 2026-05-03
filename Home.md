# Pic32mzCNC_V3 — CNC Motion Controller

The **Pic32mzCNC_V3** is a high‑performance 4‑axis CNC motion controller based on the
PIC32MZ2048EFH100 MCU. It implements a modern S‑curve motion planner, a 100 kHz
interpolator, and a fully GRBL‑compatible command interface.

This Wiki provides a structured overview of the hardware, firmware, motion
pipeline, and configuration. For full technical detail, refer to the
[CNC_FIRMWARE_BOOK.md](../blob/master/docs/readme/CNC_FIRMWARE_BOOK.md).

---

## Key Features
- 4‑axis motion (XYZ + A)
- 7‑phase S‑curve motion planning
- 100 kHz interpolator ISR
- DDS‑based step generation
- GRBL v1.1 compatible G‑code and protocol
- Laser mode with real‑time power scaling
- Homing, limits, soft limits, safety alarms
- Persistent NVM settings (`SETTINGS_VERSION = 8`)
- Runtime per-axis driver selection (`$260–$263`) — TMC5160 or DRV8825 without firmware rebuild
- TMC5160 SPI configuration — StealthChop, SpreadCycle, current and microstepping (`$200–$253`)
- Modular, clean firmware architecture

---

## Wiki Contents
1. [Hardware Architecture](Hardware-Architecture)
2. [Firmware Architecture](Firmware-Architecture)
3. [Motion Pipeline](Motion-Pipeline)
4. [G‑Code & Protocol Support](GCode-and-Protocol)
5. [S‑Curve Motion Planning](SCurve-Motion)
6. [Interpolator & DDS Step Generator](Interpolator-DDS)
7. [Coordinate Systems & Kinematics](Coordinate-Systems)
8. [Homing, Limits & Safety](Homing-and-Safety)
9. [Spindle & Laser Control](Spindle-and-Laser)
10. [Settings & NVM](Settings-and-NVM)
11. [Build, Flashing & Development](Build-and-Flashing)

---

## Full Documentation
The complete firmware book is available here:

📘 **CNC_FIRMWARE_BOOK.md**  
A detailed 90 KB technical reference covering architecture, algorithms, and
implementation details.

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

# S‑Curve Motion Planning

The planner uses a **7‑phase S‑curve** profile for smooth, jerk‑limited motion.

---

## Why S‑Curves?
- Reduced vibration
- Better surface finish
- Lower mechanical stress
- Improved high‑speed stability

---

## 7‑Phase Profile
1. Jerk‑limited acceleration ramp‑up  
2. Constant jerk acceleration  
3. Jerk‑limited acceleration ramp‑down  
4. Constant velocity  
5. Jerk‑limited deceleration ramp‑up  
6. Constant jerk deceleration  
7. Jerk‑limited deceleration ramp‑down  

---

## Lookahead
- Multi‑segment analysis
- Junction deviation algorithm
- Ensures smooth transitions between moves

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → S‑Curve Planning**.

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

# Settings & NVM

All persistent configuration is stored in NVM.

---

## Settings Structure
Includes:
- Steps/mm
- Max feed rates
- Accelerations
- Junction deviation
- Limits
- Homing behaviour
- Laser mode
- Spindle PWM parameters

---

## Persistence
- Settings stored in flash
- `$RST=*` resets to defaults
- `$RST=$` resets only settings

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Settings & NVM**.

# Build, Flashing & Development

This page summarises how to build and flash the firmware.

---

## Toolchain
- Microchip XC32 compiler
- MPLAB X or command‑line build

---

## Building
- Standard Makefile or MPLAB project
- Produces `.hex` file

---

## Flashing
- Use PICkit or ICD
- Bootloader support optional
- Ensure correct configuration bits

---

## Debugging
- UART console
- Status reports
- Planner buffer inspection

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Build & Development**.





