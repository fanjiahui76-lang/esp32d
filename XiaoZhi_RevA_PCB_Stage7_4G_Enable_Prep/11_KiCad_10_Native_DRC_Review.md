# KiCad 10.0.8 native DRC review

Date: 2026-12-13
Branch: `proposal/jlx-out-plus5mm`
Reviewed source board blob: `b05447d357a42db2d0b3e6811a94140e9ba7ac30`
KiCad version: 10.0.8

## Native DRC run #94

- Workflow run: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008211550
- DRC artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008211550/artifacts/16631615181
- The workflow made a temporary copy of the proposal PCB/project/custom footprint library, ran zone refill, and saved the review copy. The repository source PCB was not overwritten.
- Command: `kicad-cli pcb drc --refill-zones --save-board --format report --output /work/drc.rpt --severity-all --exit-code-violations`

### Result

- Copper/geometric DRC errors: **0**
- Unconnected pads: **0**
- Footprint errors: **0**
- Remaining violations: **2 warning-level `lib_footprint_mismatch`**

Both warnings are marked by KiCad as `Local override; warning`:

1. `Header_1x22_P2.54_Horizontal_J3`, instance J3 at (56.6700 mm, 42.7000 mm).
2. `R_0603_1608Metric_Pullup_R_EN1`, instance R_EN1 at (26.8000 mm, 11.5000 mm).

The report contains no copper-clearance, short-circuit, drill, mask, footprint-geometry or unconnected-pad errors. The Actions job returns nonzero because `--exit-code-violations` also treats these warning violations as a nonzero result. Keep both warnings visible; do not suppress them or weaken design rules just to obtain a green status.

## Corrections represented in the reviewed board

- MAX98357A physical pad mapping and 180° labelled-side assembly orientation recorded.
- INMP441 physical pad mapping and 90° counterclockwise labelled-side assembly orientation recorded.
- MIC VDD and MAX98357A VIN/SD supply pads connected to +3V3_DEV.
- Three congested transition vias set to 0.50 mm copper diameter / 0.30 mm drill; project minimum via/drill settings are 0.50/0.30 mm and minimum annular ring 0.10 mm.
- MIC_WS was rerouted through the lower B.Cu corridor and the nearby +5V_SYS trunk shifted 0.20 mm to restore spacing.
- LCD_DC transition route was reconnected; DRC confirms zero unconnected pads after zone refill.
- J3 and R_EN1 retain dedicated custom library footprint names; the two local-override warnings remain.

## Gerber / Excellon export

- KiCad 10.0.8 export workflow: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008342304
- Export artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49008342304/artifacts/16631246120
- Exported layers: F.Cu, B.Cu, F.Paste, B.Paste, F.Mask, B.Mask, F.SilkS, B.SilkS, Edge.Cuts.
- Additional outputs: Gerber job file, PTH/NPTH Excellon files, PTH/NPTH drill maps, drill report and manifest (16 files total).
- Drill report: 113 plated holes, 0 non-plated holes.
- Export used a temporary copy and `--check-zones`; the source board's zone fill was not saved back into the repository.
- The package is explicitly marked `PREVIEW ONLY - NOT APPROVED FOR FABRICATION`.

## Remaining release gates

- Reconcile the two local footprint override warnings without changing pad geometry, pad numbers or net assignments.
- Fill/save the GND zone in the source board and visually inspect return paths and thermal reliefs.
- Create a native `.kicad_sch` and run ERC.
- Verify TFT mounting holes, ML307R carrier fit, tactile-switch lead geometry/contact pairing, LX-LBCE1 terminal holes and J_LX_OUT wire fit.
- Validate sustained/peak current, 5V/3V3 voltage drop, regulator loading and thermal rise.
- Only after those checks pass should a final manufacturing package be reviewed and released.

A clean copper/connectivity DRC does not prove assembled operation or electrical/thermal safety. Current release state remains **NOT FOR FABRICATION**.
