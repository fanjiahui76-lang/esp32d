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

## LX-LBCE1 terminal polarity mapping — resolved from repository photos

The earlier text conflict in `07_LX-LBCE1_Preliminary_Footprint_Notes.md` has been corrected using the seller's annotated terminal image `6d324a1fb2fcbb3bb32a70d659526d01.jpg`:

- The seller image labels the left-hand terminal in the 5V row as 5V input/output negative and the right-hand terminal as 5V input/output positive.
- It labels the lower-left battery terminal B+ and the lower-right battery terminal B-.
- With the custom footprint's USB-C edge oriented toward -Y, that corresponds to pad 1 = 5V+, pad 2 = 5V-/GND, pad 3 = B+, pad 4 = B-.
- The seller dimension image `40b39b8c098c7f3cf6050434d5374742.jpg` supports the 26 x 19 mm envelope and the 17.00 mm B+ to B- spacing.

This resolves the **pad identity/documentation conflict**. It does not freeze the estimated pad-center coordinates, copper diameters, drill sizes, or module keep-outs. The four-terminal module footprint is still separate and is not placed in the reviewed main PCB. J_LX_OUT remains only the main-board two-wire +5V/GND connection.

## Still not verified

- KiCad native DRC/ERC; no pass claim is made.
- Actual filled GND copper and thermal reliefs in pcbnew.
- LX-LBCE1 physical terminal centers, drill sizes, copper diameters, and mechanical fit against a dimensioned drawing or 1:1 check.
- J_LX_OUT wire-hole fit and solder-wire mechanical clearance.
- 5V load/transient capacity, 3V3 regulator load/temperature, and board temperature rise.
- TFT connector alignment to the actual display, and physical fit of the four tactile switches.
- Gerber/Excellon generation and fabrication review.

## Decision

Keep the J_LX_OUT +5 mm placement as a proposal only. The LX-LBCE1 pad numbering/polarity has been corrected in the documentation, but its mechanical footprint remains PRELIM. Refill zones in KiCad and run native DRC/ERC in a real KiCad environment before merging or fabrication.
