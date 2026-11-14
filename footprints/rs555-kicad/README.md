# Mabuchi RS-555PJ-3255 KiCad files

This folder contains a basic two-pin schematic symbol and a custom PCB footprint for the RS-555PJ-3255 motor terminal interface.

## Included

- `Mabuchi_RS555_Custom.kicad_sym` — symbol with pin 1 = A and pin 2 = B.
- `Mabuchi_RS555_Custom.pretty/Motor_Mabuchi_RS-555PJ-3255_Terminals.kicad_mod` — approximate rear-terminal layout.
- `Mabuchi_RS555_Custom.kicad_pro` — KiCad project settings scaffold.

## Footprint assumptions

The footprint follows the user's sketch: terminals are arranged left and right on a horizontal 24 mm pitch, with pin 1 / A on the red-marked left side. Rectangular plated through-hole pads are provisional 5.0 x 4.0 mm and rotated 90 degrees so their long edges are vertical and face each other across the gap. The pads have matching 3.4 x 1.2 mm oval slots. These slots assume blade terminals up to 3.4 mm wide and 1.2 mm thick; measure the motor tabs before fabrication. Separate F.CrtYd boxes provide 0.5 mm clearance around the pads only; the motor body outline remains on drawing/fabrication reference layers and does not block component placement. The Ø30.1 mm circle is shown as a mechanical reference only. The original drawing's 26.0 mm dimension is not used for the terminal pitch in this sketch-based version.

Before fabrication, compare the footprint to the actual motor. Confirm terminal centers, terminal contact face size, orientation, polarity, clearances, motor-case contact, and whether the tabs are intended to be surface-soldered or inserted through slots. The rectangular pads and inferred pitch are not manufacturer-approved dimensions. For a high-current motor, use wide copper pours/traces and mechanically support the motor independently of the solder joints.

The footprint's `Cmts.User` cross and label are review markers; remove or hide them before manufacturing output. The F.CrtYd rectangle is a provisional placement envelope, not the motor body shape.

Manufacturer product page: https://product.mabuchi-motor.com/detail.html?id=224
