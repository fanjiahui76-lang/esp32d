# Power and footprint static audit — proposal branch

Date: 2026-12-12
Branch: proposal/jlx-out-plus5mm
Reviewed PCB: XiaoZhi_RevA5_1_AMP3V3_JLX_OUT_plus5mm_PROPOSAL.kicad_pcb

## Confirmed from the current PCB file

- Board outline coordinates span 0–90 mm in X and 0–60 mm in Y (90 x 60 mm nominal outline).
- J_LX_OUT is a two-pad through-hole footprint at (32.000, 34.500) mm.
- J_LX_OUT pad 1 is +5V_SYS; pad 2 is GND.
- J_LX_OUT pad pitch is 2.54 mm; copper size 2.0 x 2.0 mm; drill 1.2 mm. The footprint description explicitly calls this provisional.
- The PCB contains a B.Cu GND zone boundary from (0.5,0.5) to (89.5,59.5), with 0.25 mm pad clearance and thermal gap/bridge settings. The zone has a fill setting, but the file contains no generated filled-zone polygons. Therefore, actual ground-plane connectivity and thermal reliefs are not confirmed by this file.
- The +5V_SYS power tracks visible in the PCB data use 1.2 mm width on B.Cu in the listed segments. This is a geometric design choice only; it does not prove that the complete power path, connector, module, battery, or thermal performance is adequate.

## Blocking documentation inconsistency — LX-LBCE1 5V terminal numbering

The document `07_LX-LBCE1_Preliminary_Footprint_Notes.md` contradicts itself:
- Its source/numbering explanation says full-module pad 1 = 5V+ and pad 2 = 5V-.
- Its coordinate table says pad 1 is the right-side 5V+ terminal and pad 2 is the left-side 5V- terminal.
- But its “Evidence-backed electrical identity” line reverses these, stating pad 1 = 5V- and pad 2 = 5V+.

This audit does not guess which line is correct. The seller's original terminal labels/photo must be checked before any four-terminal module footprint or wiring diagram is frozen. The four-terminal LX-LBCE1 module footprint is not placed in the reviewed main PCB; J_LX_OUT is only the main-board two-wire +5V/GND connection.

## Still not verified

- KiCad native DRC/ERC; no pass claim is made.
- Actual filled GND copper and thermal reliefs in pcbnew.
- LX-LBCE1 physical terminal centers, drill sizes, copper diameters, and polarity/numbering against the actual module.
- J_LX_OUT wire-hole fit and solder-wire mechanical clearance.
- 5V load/transient capacity, 3V3 regulator load/temperature, and board temperature rise.
- TFT connector alignment to the actual display, and physical fit of the four tactile switches.
- Gerber/Excellon generation and fabrication review.

## Decision

Keep the J_LX_OUT +5 mm placement as a proposal only. Do not release this board for fabrication. Resolve the LX-LBCE1 5V terminal-numbering contradiction from the original module markings before assigning the four module pads. Then refill zones in KiCad and run native DRC/ERC in a real KiCad environment.
