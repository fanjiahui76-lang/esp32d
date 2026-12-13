# Latest routing and pinout change log — 2026-12-13

Branch: proposal/jlx-out-plus5mm
Purpose: record the changes confirmed by KiCad 10.0.8 native DRC.

## Module pinout corrections from uploaded photos

### MAX98357A amplifier
- Labelled-side physical order is LRC, BCLK, DIN, GAIN, SD, VIN, GND.
- Install the module 180° relative to the labelled-side photo.
- J_AMP pad1–7 is GND, VIN/+3V3_DEV, SD/+3V3_DEV, GAIN/GND, DIN, BCLK, LRC.

### INMP441 microphone
- Labelled-side photo columns: left L/R, WS, SCK; right GND, VDD, SD.
- Install the module 90° counterclockwise relative to the labelled-side photo.
- J_MIC pad1–6 is GND, VDD/+3V3_DEV, SD/MIC_SD, L/R/GND, WS/MIC_WS, SCK/MIC_SCK.

## Power and signal routing changes

- MIC VDD branch runs from the plated J_AMP pad3 3.3V node (15.46,29) to J_MIC pad2 (13,38).
- A B.Cu 0.8 mm track connects J_AMP pad2 VIN (12.92,29) to pad3 SD (+3V3_DEV); both module supply pins share 3.3V.
- MIC_SCK leaves J_MIC pad6 through a B.Cu lower-board corridor, transitions at (9,43.5), then returns to the existing F.Cu route.
- MIC_SD, MIC_SCK and LCD_CS transition vias use 0.40 mm copper diameter / 0.20 mm drill; the project constraints match these values.
- The 4G_EN and text-button routes retain the earlier clearance improvements.

## Native DRC checkpoint

KiCad 10.0.8 run 49000528263, artifact 16627841941, used zone refill on a temporary copy and reported 0 copper/geometric errors, 0 unconnected pads, 0 footprint errors, and 2 local library mismatch warnings (J3 and R_EN1).

## Still open — do not release

- Two lib_footprint_mismatch warnings remain; keep visible and reconcile rather than suppress.
- Source-board GND zone is defined but saved fill polygons are not present; the DRC artifact includes the refilled review copy.
- No native schematic/ERC.
- TFT four-hole mounting pattern and ML307R carrier fit are not frozen.
- Tactile-switch hole diameter and internal contact pairing remain provisional.
- LX-LBCE1 terminal center/drill geometry and J_LX_OUT solder-wire fit remain provisional.
- Power current/transient capability, voltage drop and thermal rise are untested.
- Gerber and Excellon manufacturing outputs are not generated.

The proposal remains NOT FOR FABRICATION.