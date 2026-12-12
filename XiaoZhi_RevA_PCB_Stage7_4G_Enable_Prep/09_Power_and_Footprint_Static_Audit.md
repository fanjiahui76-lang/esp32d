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

## Review of the uploaded DRC-equivalent report

The repository-root file `DRC_Report_Stage7.txt` reports eight findings for `XiaoZhi_RevA5_1_AMP3V3.kicad_pcb` (Rev A.6), including a 0.163 mm MIC_WS-to-J_LX_OUT pad 1 clearance at the former connector location. That report describes itself as a DRC-equivalent script check, not KiCad's native DRC.

The connector in the proposal is moved from X=27.0 mm to X=32.0 mm. A fresh local geometry calculation against the current proposal PCB gives:
- J_LX_OUT pad 1 (+5V_SYS) to the nearest different-net copper track: approximately 1.805 mm copper-edge clearance (MIC_WS, F.Cu).
- J_LX_OUT pad 2 (GND) to the nearest different-net copper track: approximately 0.940 mm copper-edge clearance (+5V_SYS, B.Cu).

Therefore, the specific 0.163 mm clearance finding at the old X=27.0 mm connector position is not reproduced at the moved proposal position by this local check. This is not a full-board DRC and does not prove every clearance is compliant.

The seven TRACK_WIDTH findings in the uploaded report are based on its stated netclass widths (PWR3V3 0.8 mm and default 0.25 mm). The currently fetched `.kicad_pro` contains only the Default netclass (0.25 mm track width, 0.2 mm clearance) and no PWR3V3/PWR5V netclass assignments. Consequently, those width findings need to be checked against the intended electrical design rules and actual load current; they should not be treated as confirmed native KiCad DRC errors merely from this script report.

## MAX98357A 3V3 supply branch update

The uploaded DRC-equivalent report flagged the 0.25 mm `+3V3_DEV` segment from (20,25) to (15.46,29). This branch feeds the MAX98357A supply connection, so it was widened and rerouted in the proposal PCB:
- New F.Cu path: (20,25) -> (20,27) -> (15.46,27) -> (15.46,29).
- All three new segments are 0.80 mm wide.
- The MAX98357A VIN and SD pads remain on `+3V3_DEV`; their existing 0.80 mm B.Cu link is retained.
- Local geometry check found at least 0.50 mm copper-edge clearance from the new route to the nearby 0.60 mm 4G_EN via at (18,25.8), and at least 0.675 mm to the adjacent 0.25 mm 4G_EN track. This is a local calculation, not native DRC.

The three other 0.25 mm `+3V3_DEV` segments in the uploaded report lead to R_EN1's 10 kΩ pull-up pad. They carry the pull-up bias current rather than the MAX98357A supply current, so they have not been indiscriminately widened.

## PCB-to-netlist reference and pad assignment cross-check

A static comparison was run between the current proposal PCB and `XiaoZhi_RevA5_1_AMP3V3.net`:
- 74 netlist pad nodes were compared with 74 PCB pads that have assigned nets.
- After correcting the ML307R carrier reference from `J4G` to `J_4G` in the proposal PCB files, all 74 reference/pin/net assignments match; no unmatched assigned pads remain.
- The check compares footprint reference, pin number, and net name only. It does not prove that all assigned pads are physically routed or electrically connected; GND pads still depend on the unfilled zone, and several nets/pads remain incomplete in the current routing draft.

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


## Latest proposal-branch static verification (2026-12-12)

After the latest proposal routing and tactile-switch pad updates, a fresh coordinate-based scan of blob `5dc0c54439017abd126ea090ea62129015938540` checked 220 track segments, 17 vias, and 97 footprint pads:
- different-net same-layer track-to-track: 0 findings below 0.20 mm;
- different-net via-to-track: 0 findings below 0.20 mm;
- different-net track-to-pad: 0 findings below 0.20 mm;
- different-net via-to-pad: 0 findings below 0.20 mm;
- different-net via-to-via: 0 findings below 0.20 mm;
- static graph: every non-GND net joins its assigned pads as one connected component.

Routing changes included moving the AMP_LRC transition away from KEY_VOL_UP, rerouting text-button traces through gaps in the ESP32 header row, improving the 4G_EN/ML307_RXD route separation, and local neckdowns/smaller vias around the MIC and LCD transition bottlenecks. The four tactile-switch footprints are modeled with pad 1 = signal, pad 3 = GND, pads 2/4 = NC internal duplicate contacts; check the actual switch common-contact pairs before assembly.

This is still a custom coordinate calculation, not KiCad native DRC. The GND zone is still unfilled and excluded from the connected-component pass. The small 0.20 mm drills and 0.15 mm local signal tracks must be checked against the intended board-house process. The board remains NOT FOR FAB until KiCad native DRC, filled-zone review, mechanical validation, power/thermal tests, and manufacturing output review are complete.
