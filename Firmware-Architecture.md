# Firmware Architecture

The firmware has two execution domains with a narrow handoff: the main loop plans and loads complete moves, while the Timer 4 interrupt executes the active move at a fixed rate. Planning math and protocol handling stay out of the step-generation ISR.

---

## Main Loop Domain
`APP_Tasks()` runs cooperatively. Each iteration services the UART/G-code parser, homing and probe state, incremental arc generation, and the motion controller.

Responsibilities:
- Read and parse incoming G-code and real-time protocol bytes
- Dispatch accepted commands through the motion bridge
- Apply coordinate transforms, motion limits, and command-specific state
- Add moves to the 64-entry trajectory lookahead queue and recalculate profiles
- Generate arc chords incrementally so long arcs do not block the loop
- Load the next move when the interpolator is idle or a move completes
- Handle settings, homing, probe monitoring, status reporting, and deferred protocol responses

The parser applies backpressure when the motion bridge cannot accept a command. The command remains buffered and no `ok` is sent until dispatch succeeds. This ties sender flow control to trajectory capacity rather than an independent command queue.

---

## Real-Time Domain (Timer 4 ISR)
Timer 4 runs at a fixed **100 kHz** rate while a move is active. `INTERPOLATOR_Tick()` evaluates the active move's precomputed seven-phase S-curve at the current elapsed time.

Responsibilities:
- Evaluate instantaneous velocity from the active S-curve profile
- Convert velocity and each axis direction vector into DDS increments
- Accumulate each axis independently and emit STEP pulses on accumulator overflow
- Update live step-position counters as pulses are emitted
- Perform the active soft-stop deceleration and, in laser mode, scale PWM with velocity

The ISR does not parse G-code, run lookahead, or perform move-planning geometry. Direction pins and move data are prepared when the main loop loads a move. Timer 4 is stopped between moves.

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
```mermaid
flowchart LR
	UART[UART RX ring] --> PARSER[GCODE_Tasks parser]
	PARSER -->|accepted event| BRIDGE[MOTION_ProcessGcodeEvent]
	BRIDGE -->|linear, jog, cycle move| PLANNER[TRAJECTORY_AddMove and Recalculate]
	BRIDGE -->|arc parameters| ARC[Incremental arc generator]
	ARC -->|one chord per loop iteration| PLANNER
	PLANNER --> QUEUE[64-move S-curve lookahead queue]
	QUEUE -->|next move when ready| LOAD[INTERPOLATOR_LoadMove]
	LOAD --> TIMER[Timer 4 at 100 kHz]
	TIMER --> ISR[INTERPOLATOR_Tick ISR]
	ISR --> DDS[Per-axis DDS accumulators]
	DDS --> GPIO[STEP GPIO and live position counters]

	UART -. real-time bytes .-> RT[Real-time command handler]
	RT -. status, overrides, hold/resume, jog cancel .-> PARSER
	RT -. motion control .-> TIMER
	ESTOP[External E-stop interrupt] -->|disable steppers, stop timer and spindle, alarm| GPIO
```

The regular move path is **parse → dispatch → plan → load → interpolate → step**. Arc commands first initialize state in the motion bridge; the main loop then converts the arc into line-segment chords and feeds those through the same planner and execution path. Status queries read live step counters, while the trajectory queue and active interpolator state determine whether motion is running.

---

## Modules
- **G-code parser** (`srcs/gcode/gcode_parser.c`) — UART buffering, command parsing, modal state, inline event dispatch, real-time bytes, and sender flow control
- **Motion bridge** (`srcs/motion/motion_bridge.c`) — Event-to-motion conversion, coordinate transforms, limit checks, jog/homing/canned-cycle integration, and incremental arc generation
- **Trajectory planner** (`srcs/motion/trajectory.c`) — 64-move lookahead queue, axis-limited rates/acceleration/jerk, junction blending, and seven-phase S-curve profiles
- **Interpolator** (`srcs/motion/interpolator.c`) — Loads a planned move, evaluates its S-curve at 100 kHz, and drives the per-axis DDS accumulators
- **GPIO and position utilities** (`srcs/utils/utils.c`) — Step/direction outputs, axis settings, and live step-position access used by motion and status reporting
- **Application** (`srcs/app.c`) — Cooperative service order, settings initialization, homing/probe monitoring, alarms, and E-stop callback
- **Spindle** (`srcs/motion/spindle.c`) — PWM control and laser-mode power scaling; the interpolator applies the per-tick velocity scale

---

## Control and Safety Paths
- `?` status queries and override bytes are serviced by the parser's real-time byte handler; they do not enter the trajectory queue.
- `!` requests a controlled feed hold. The interpolator decelerates to zero, after which the motion controller finalizes the hold; `~` resumes motion.
- `0x85` cancels jog-tagged moves without discarding ordinary G-code moves.
- Probe monitoring runs in the main loop while a probe move executes. A trigger stops motion and captures position from live step counters.
- The external E-stop interrupt disables the steppers, stops Timer 4, disables spindle PWM, and sets the application alarm state immediately.

## Related Pages
- [Motion Pipeline](Motion-Pipeline)
- [S-Curve Motion](SCurve-Motion)
- [Interpolator and DDS](Interpolator-DDS)
- [G-Code and Protocol](GCode-and-Protocol)
- [Homing and Safety](Homing-and-Safety)
