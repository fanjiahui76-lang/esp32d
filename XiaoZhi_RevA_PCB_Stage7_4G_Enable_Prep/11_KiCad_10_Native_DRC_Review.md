# KiCad 10.0.8 native DRC review

Date: 2026-12-13
Branch: proposal/jlx-out-plus5mm
Reviewed source board blob: a1c8f7b8b723bfaa63719a760a2a0424879d0ac4
Workflow run: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49000528263
DRC artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49000528263/artifacts/16627841941
KiCad version: 10.0.8

## Command and method

The GitHub Actions workflow copied the proposal PCB, project file, and custom footprint library into a temporary directory, then ran:

kicad-cli pcb drc --refill-zones --save-board --format report --output /work/drc.rpt --severity-all --exit-code-violations

KiCad refilled the B.Cu GND zone on the temporary review copy and saved that copy as review.kicad_pcb. It did not overwrite the repository source PCB.

## Result

- Copper/geometric DRC errors: 0
- Unconnected pads: 0
- Footprint errors: 0
- Remaining warning-level violations: 2

The two findings are lib_footprint_mismatch warnings marked by KiCad as Local override; warning:
1. Header_1x22_P2.54_Horizontal, instance J3 at (56.6700 mm, 42.7000 mm).
2. R_0603_1608Metric_Pullup, instance R_EN1 at (26.8000 mm, 11.5000 mm).

They are library-versus-board-instance synchronization warnings, not reported copper-clearance, short-circuit, drill, mask, or unconnected-pad violations. Keep them visible and reconcile the library copies; do not suppress them merely to get a green CI result. The CI job exits nonzero because --exit-code-violations also returns a nonzero code when warning violations exist.

## Corrections included in this DRC run

- Remapped J_AMP to match the photographed MAX98357A pin order; install the module 180° relative to its labelled-side photo. Pad1–7 = GND, VIN, SD, GAIN, DIN, BCLK, LRC.
- Remapped J_MIC to match the photographed INMP441 terminal order; install the module 90° counterclockwise relative to its labelled-side photo. Pad1–6 = GND, VDD, SD, L/R(GND), WS, SCK.
- Connected MIC VDD to +3V3_DEV and joined MAX98357A VIN and SD to the same 3.3V supply.
- Reduced the three congested transition vias to 0.40 mm copper diameter / 0.20 mm drill. Project constraints specify 0.40 mm minimum via diameter, 0.20 mm minimum drill, and 0.10 mm minimum annular ring.
- Connected J_AMP pad2 VIN to pad3 SD on +3V3_DEV. This corrected the last unconnected 3.3V pad.

## Source-board and review-copy distinction

The repository source PCB still contains the GND zone definition but does not yet contain saved filled-zone polygons. KiCad filled the zone on the temporary review copy for this DRC run. The artifact contains the refilled review.kicad_pcb, useful as an inspection copy; the source proposal board remains separately editable.

## Remaining release gates

- Resolve or explicitly accept the two local library override warnings after reconciling the custom footprint library.
- Save/refill the GND zone in the source board and inspect thermal reliefs and GND return.
- Create a native .kicad_sch schematic and run ERC.
- Finish mechanical checks: TFT mounting holes, ML307R carrier fit, tactile-switch lead geometry, LX-LBCE1 terminal holes and J_LX_OUT wire fit.
- Validate sustained/peak current, 5V/3V3 voltage drop, and thermal rise.
- Generate and review Gerber/Excellon only after mechanical and electrical gates are closed.

This DRC is a geometric checkpoint, not proof that the assembled device works or that the board is ready for fabrication. Current status remains NOT FOR FABRICATION.