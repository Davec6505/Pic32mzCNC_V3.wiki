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
- Per-axis driver type (see below)
- TMC5160 chopper, current and microstepping parameters (see below)

Current NVM version: **`SETTINGS_VERSION = 8`**  
Version mismatch on boot triggers automatic factory reset.

---

## Per-axis Driver Type (`$260–$263`)

Selects the stepper driver for each axis at runtime — no firmware rebuild required.

| Parameter | Axis | Value | Driver |
|-----------|------|-------|--------|
| `$260`    | X    | `1`   | TMC5160 (SPI configuration) |
| `$261`    | Y    | `1`   | TMC5160 |
| `$262`    | Z    | `2`   | DRV8825 / step‑dir only |
| `$263`    | A    | `2`   | DRV8825 / step‑dir only |

Default: `2` (DRV8825) for all axes.  
Changing to `1` immediately applies TMC5160 SPI settings for that axis.  
Values persist across power cycles.

---

## TMC5160 Parameters (`$200–$253`)

Only active when `HAS_TMC5160_AXIS` is defined at compile time and the axis `$26x` is set to `1`.

| Range       | Parameter          | Values |
|-------------|--------------------|--------|
| `$200–$203` | Chopper mode X–A   | `1` StealthChop, `2` SpreadCycle, `3` Mixed, `4` CoolStep |
| `$210–$213` | Run current X–A    | `0–31` |
| `$220–$223` | Hold current X–A   | `0–31` |
| `$230–$233` | Microstep res X–A  | `0`=256µ … `8`=full-step |
| `$240–$243` | TPWMTHRS X–A       | StealthChop→SpreadCycle crossover |
| `$250–$253` | TCOOLTHRS X–A      | CoolStep lower velocity threshold |

---

## Persistence
- Settings stored in flash
- `$RST=*` resets to defaults
- `$RST=$` resets only settings

---

## More Detail
See **CNC_FIRMWARE_BOOK.md → Settings & NVM**.
