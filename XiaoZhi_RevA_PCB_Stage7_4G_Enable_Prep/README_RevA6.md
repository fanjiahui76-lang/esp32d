# XiaoZhi Rev A.6 — FAB-READY prototype PCB data

**Status: FAB-READY for prototype PCB fabrication data.**

The proposal branch contains the routed, zone-filled Rev A.6 board. The Gerber and Excellon release is exported from the verified board snapshot at commit `1b0932789bd81e82f7a0696ea17799030b105693`, rather than from later diagnostic-only edits.

## Project files

- `XiaoZhi_RevA5_1_AMP3V3_JLX_OUT_plus5mm_PROPOSAL.kicad_pcb`: proposal PCB with saved GND zone fill.
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pro`: KiCad project settings.
- `XiaoZhi.pretty/` and `fp-lib-table`: local footprint library.
- `03_Stage_Status_and_Open_Items.md`: release status, DRC exception record, and remaining assembly/power checks.
- `06_Next_Stage_Checklist.md`: prototype assembly and system-validation checklist.

## DRC status

KiCad 10.0.8 reports two warning-level `lib_footprint_mismatch` items (J3 and R_EN1), both classified as `Local override; warning`. The report also shows 0 unconnected pads and 0 footprint errors. These two library-hygiene warnings are accepted and documented; they are not being suppressed.

## Remaining validation

TFT mounting-hole fit, ML307R carrier fit, button lead geometry, LX-LBCE1 terminal fit, supply-current/thermal margins, and native schematic/ERC remain open for assembly and system validation. This FAB-READY designation is for the prototype PCB manufacturing data package, not final system qualification.

## Final manufacturing data

- Exact source snapshot: `1b0932789bd81e82f7a0696ea17799030b105693`.
- Gerber/Excellon workflow: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056403653
- Final artifact: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056403653/artifacts/16652051011
- Output: 9 Gerber layers, Gerber Job, PTH/NPTH Excellon files, drill maps and report; 113 plated holes, 0 NPTH holes.
- DRC exception report: https://github.com/fanjiahui76-lang/esp32d/actions/runs/49056424706 — exactly two accepted library warnings (J3 and R_EN1), 0 unconnected pads, 0 footprint errors.
