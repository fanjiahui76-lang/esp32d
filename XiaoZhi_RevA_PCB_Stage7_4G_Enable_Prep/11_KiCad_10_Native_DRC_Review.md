# KiCad 10.0.8 native DRC review

Date: 2026-12-12
Branch: `proposal/jlx-out-plus5mm`
Reviewed branch head: `c6dd0d0aad6fe69cea342445e7337df5cd0b1883`
PR merge test commit: `4df16eddcf8e9f19c6a5b78ad3b5b2a6a3e41ee1`
Workflow run: [KiCad PCB DRC #47](https://github.com/fanjiahui76-lang/esp32d/actions/runs/48998860630)
KiCad version: 10.0.8

## Result

The repository's GitHub Actions workflow copied the proposal PCB and project library into a temporary directory, ran:

`kicad-cli pcb drc --refill-zones --save-board --format report --output /work/drc.rpt --severity-all --exit-code-violations`

KiCad refilled zones on the temporary review copy and completed the native DRC. The job exited with code 5 because it found two warning-level violations.

- **Errors:** 0
- **Warnings / violations:** 2
- **Unconnected pads:** 0
- **Footprint errors:** 0

## Remaining native DRC findings

Both findings are `lib_footprint_mismatch` warnings marked by KiCad as `Local override; warning`:

1. `Header_1x22_P2.54_Horizontal`, instance J3 at (56.6700 mm, 42.7000 mm).
2. `R_0603_1608Metric_Pullup`, instance R_EN1 at (26.8000 mm, 11.5000 mm).

These are library-versus-board-instance synchronization warnings, not reported copper-clearance, solder-mask, drill, or unconnected-pad errors. They should be reconciled against the custom library and rechecked; do not suppress them merely to obtain a green CI result.

## Interpretation and limits

- The native DRC run found zero unconnected pads after refilling the GND zone in the temporary copy.
- The saved, refilled board is included in the workflow artifact; the repository's source PCB was not overwritten by the temporary DRC run.
- This run does not constitute ERC: the project currently has no native `.kicad_sch` schematic.
- A clean DRC does not prove electrical performance, power transient capability, thermal performance, module orientation, mounting-hole fit, or fabrication-house process compatibility.
- The board remains **NOT FOR FABRICATION** until the library warnings are resolved, the mechanical/electrical open items are closed, and the final manufacturing files are reviewed.

## Evidence

- Workflow run: https://github.com/fanjiahui76-lang/esp32d/actions/runs/48998860630
- DRC artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/48998860630/artifacts/16626279640
