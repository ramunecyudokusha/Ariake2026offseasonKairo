# Mabuchi MS-555VM-5524 (Mechanical) / RS-555PJ-3255 (Electrical) KiCad Library

This folder contains a dedicated KiCad symbol and custom rear-terminal PCB footprint separating the **MS-555VM-5524 mechanical envelope** from the earlier provisional `rs555-kicad` library, while keeping the **RS-555PJ-3255 electrical requirements** as the motor driver target.

## Included

- `Mabuchi_MS555VM_Custom.kicad_sym` — symbol `Motor_MS-555VM-5524_RS555PJ_Spec` (Pin 1 = `+` / RED MARK, Pin 2 = `-`).
- `Mabuchi_MS555VM_Custom.pretty/Motor_Mabuchi_MS-555VM-5524_Rear_Terminals.kicad_mod` — rear-terminal footprint aligned to the `MS-555VM-5524` outline drawing.
- `Mabuchi_MS555VM_Custom.kicad_pro` — KiCad project settings scaffold.
- `fp-lib-table` / `sym-lib-table` — local library table definitions.

## Mechanical Specifications (`MS-555VM-5524` Drawing)

From the `MS-555VM-5524` outline drawing (unit: mm, rear view looking from PCB top down onto the motor back):

- **Outer Envelope (`Ø38.5 MAX.`)**: Flux ring max diameter `Ø38.5 mm` (`R = 19.25 mm`, shown on `F.Fab` and `Dwgs.User`).
- **Motor Can (`Ø35.8`)**: Main steel body diameter `Ø35.8 mm` (`R = 17.90 mm`, `57.0 mm` body length).
- **Rear End-Bell (`Ø30.1`)**: Inner plastic cap reference circle `Ø30.1 mm` (`R = 15.05 mm`).
- **Rear Bearing Boss (`Ø10.2 × 3.0`)**: Centered at `(0, 0)`, protrudes `3.0 mm` behind the rear end-bell face (`Dwgs.User` circle + `F.CrtYd` keepout `Ø11.0 mm`).
- **Rear Shaft (`Ø3.17 × 10.7 REF.`)**: Spinning rear shaft centered at `(0, 0)`, protrudes `10.7 mm` (ref.) behind the rear end-bell face.
  - Footprint provides a **`Ø6.0 mm` central NPTH (`np_thru_hole`)** so the spinning `Ø3.17 mm` shaft passes cleanly through the 1st-floor MD board without mechanical interference.
  - **Board standoff requirement**: Mount the 1st-floor PCB underside at least **3.2–3.5 mm** above the rear end-bell face so the `3.0 mm`-tall `Ø10.2 mm` bearing boss clears underneath the board while the terminal blades (`~6.0 mm` projected protrusion) still extend cleanly through a `1.6 mm` PCB for soldering.

### Terminal Pad Assumptions (Verify Against Physical Motor)

- **Positions & Polarity**:
  - Pin 1 (`+`, `RED MARK`): `(-10.0, +10.0) mm` (bottom-left in rear view), rotated `-45°` (tangential).
  - Pin 2 (`-`): `(+10.0, -10.0) mm` (top-right in rear view), rotated `-45°` (tangential).
  - *Note*: The `MS-555VM-5524` drawing does not print explicit text callouts for terminal center-to-center pitch or blade width/thickness (`26.0` and `24.0` on the rear view refer to outer/end-bell features, and `24.0` is not drawn to scale). The `(±10.0, ∓10.0) mm` coordinates (`R = 14.14 mm`, `28.28 mm` diagonal pitch) and `~6.0 mm` protrusion are derived directly from the orthogonal side (`y = ±10.0 mm`) and rear views scaled against `Ø35.8 mm`.
- **Pad & Oval Slot Size**:
  - Plated round-rect THT pads: `7.0 × 3.2 mm`, oval slots `5.2 × 1.2 mm` (sized to accommodate up to `4.8 mm` wide × `0.8 mm` thick tabs; confirm actual tab width—e.g. `2.8 mm` vs `4.8 mm`—and pitch on the physical motor with calipers before PCB fabrication).
- **Mechanical Support**: Do not rely on solder joints alone to support the MD + STM32 two-story stack against vibration or XT30 pull forces; clamp or brace the PCB assembly independently to the motor body.

## Electrical Design Requirements (`RS-555PJ-3255` Target)

- **Nominal Voltage**: `12 V` DC (operating range `9–16 V`)
- **No-Load Current**: `0.13 A` (`4,400 r/min`)
- **Max Efficiency Point**: `0.93 A` (`3,860 r/min`, `19.6 mN·m`, `7.92 W`)
- **Stall Current / Torque**: `6.65 A` / `160 mN·m`
- **MD Board Target**:
  - Continuous rating: `12 V / 6 A`
  - Transient / Reverse-plugging surge: `~13 A+` (rate power stage for `30–40 V` and `≥10–15 A` continuous / `≥20–30 A` peak with hardware/software current limiting).
  - *Warning*: Note that an actual `MS-555VM-5524` motor has a `4.71 A` max-efficiency current and **`38.0 A` stall current**—only drive it with this MD if software/hardware current limiting enforces the `6 A` / `13 A` limit.
