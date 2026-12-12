# XiaoZhi Rev A.6 — Routed engineering draft

This revision adds routing for the main functional power and signal paths: +5V_SYS, +3V3_DEV, ML307R UART and active-high EN, MAX98357A I2S, INMP441 I2S, TFT SPI and all four button nets. The MAX98357A's two +3V3 supply pads are joined on the bottom layer. Navigation-key traces were moved to B.Cu perimeter corridors to avoid crossing the TFT +3V3 trunk.

## Project files
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pcb`: two-layer main PCB draft.
- `XiaoZhi_RevA5_1_AMP3V3.net`: XML netlist draft.
- `XiaoZhi_RevA5_1_AMP3V3.kicad_pro`: KiCad project settings.
- `XiaoZhi.pretty/`: custom footprint library.
- `07_LX-LBCE1_Preliminary_Footprint_Notes.md`: module footprint evidence and assumptions.
- `04_Programmatic_Check_Report.txt`: partial-routing engineering report.
- CSV/MD files: BOM, electrical and mechanical open items, and next-stage checklist.

## Outstanding
The B.Cu GND zone is defined but not refilled; native KiCad DRC/ERC has not been run; there is no native schematic; TFT mechanical positioning is not frozen; LX-LBCE1 terminal geometry and wire-hole sizes contain estimates; power and thermal margins have not been verified; Gerber/Excellon have not been generated.

**NOT FOR FABRICATION.** This is a routed engineering draft, not a production release.
