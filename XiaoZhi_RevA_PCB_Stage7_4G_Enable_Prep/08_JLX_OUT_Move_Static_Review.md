# J_LX_OUT +5 mm proposal — static review

Date: 2026-12-12
Branch: `proposal/jlx-out-plus5mm`
Base board: `XiaoZhi_RevA5_1_AMP3V3.kicad_pcb`
Proposal board: `XiaoZhi_RevA5_1_AMP3V3_JLX_OUT_plus5mm_PROPOSAL.kicad_pcb`

## Baseline integrity

The canonical board file in this branch has been restored to the same content as the `main` branch baseline (blob SHA `aad6f25a8699c8c7fd244715744ea2af2a75f9c4`). The changed layout is kept in the separate proposal-named PCB file. The pull request does not modify the canonical baseline PCB file.

## J_LX_OUT connector translation

The specific connector relocation consists of:
- J_LX_OUT footprint origin: (27.0000, 34.5000) -> (32.0000, 34.5000) mm.
- The +5V_SYS B.Cu segment endpoint at the connector: X=27.0 -> X=32.0 mm, retaining Y=33.23 mm.

The two-pad connector retains 2.54 mm pitch. Pad 1 is +5V_SYS; pad 2 is GND. The current copper pad size (2.0 x 2.0 mm) and 1.2 mm drill are provisional and still require wire-fit validation.

## Other intentional changes in the proposal PCB

The complete proposal PCB includes additional changes relative to the main baseline:
1. ML307R footprint reference corrected from `J4G` to `J_4G`, matching the netlist reference.
2. The MAX98357A `+3V3_DEV` branch was widened and rerouted using 0.80 mm F.Cu segments.
3. `KEY_TEXT_UP` and `KEY_TEXT_DOWN` were rerouted through the gaps between ESP32 header pads, with their endpoints aligned to J3 pad10/pad9. The user-confirmed GPIO assignments remain GPIO38/GPIO39; BOOT/RST were not substituted.
4. The `AMP_LRC` transition via was moved away from the KEY_VOL_UP route; local MIC_SD/MIC_SCK and LCD_CS/LCD_DC via clearances were improved using smaller vias and short local neckdowns.
5. The `4G_EN` route was moved inward from the board edge and widened to 0.25 mm; `ML307_RXD` was also moved inward to create more separation.
6. The four tactile switch footprints now assign pad1 to the function signal and pad3 to GND; pads2/pad4 remain NC duplicate contacts, consistent with the recorded internal common-contact grouping. The four button functions and GPIOs are unchanged.

These are proposed routing/layout changes, not proof of electrical performance or full-board clearance compliance.

## Local geometry review (not native DRC)

Latest custom coordinate sweep on proposal PCB SHA `5dc0c54439017abd126ea090ea62129015938540`:
- 12 footprints, 97 pads, 220 copper track segments, 17 vias.
- Different-net same-layer track-to-track clearance checks: 0 findings below 0.20 mm.
- Different-net via-to-track checks: 0 findings below 0.20 mm.
- Different-net track-to-pad checks: 0 findings below 0.20 mm.
- Different-net via-to-pad checks: 0 findings below 0.20 mm.
- Different-net via-to-via checks: 0 findings below 0.20 mm.
- A static connectivity graph found every non-GND net in one connected component. GND was excluded because its zone is still unfilled.
- J_LX_OUT pad 1 (+5V_SYS) / pad 2 (GND) remain inside the board outline; the local connector clearances previously measured were approximately 1.805 mm and 0.940 mm respectively.

The sweep is a custom geometric/static check. It does not fill zones, evaluate all KiCad object/rule types, or replace KiCad's native DRC. The 0.20 mm drilled vias and 0.15 mm local tracks also need confirmation against the selected PCB manufacturer's capabilities.

## Confirmed four-button plan

- Existing ESP32 BOOT and RST functions remain separate and unchanged.
- Added buttons: volume up, volume down, text scroll up, and text scroll down.
- Current mapping: VOL_UP=GPIO13, VOL_DOWN=GPIO14, TEXT_UP=GPIO38, TEXT_DOWN=GPIO39.
- Current netlist mapping: SW1=TEXT_UP, SW2=TEXT_DOWN, SW3=VOL_UP, SW4=VOL_DOWN. PCB pad1 carries the signal and pad3 carries GND; pads2 and 4 are NC because they duplicate the same-side internally common switch contacts.
- An earlier breadboard reference image shows an older optional-key mapping. The final user-confirmed mapping above and the current netlist take precedence over that historical prototype image.
- Physical switch lead diameter and internal contact orientation remain provisional until the actual switch is checked for the assumed same-side common pin pairs.

## Remaining release blockers

1. The B.Cu GND zone is defined but has not been refilled in KiCad; ground connectivity and thermal reliefs remain unverified.
2. KiCad native DRC/ERC have not been run. No pass status is claimed.
3. The project still has no native `.kicad_sch` schematic.
4. LX-LBCE1's four-pad terminal polarity labels are documented from the seller's annotated image, but its pad-center coordinates and drill sizes remain estimates. Its four-pad footprint is still PRELIM and is not placed on the main board.
5. J_LX_OUT wire-hole fit, solder-wire mechanical clearance, and current capacity remain unverified.
6. The GMT020-02-8P TFT module has four corner mounting holes. The INMP441 and MAX98357A physical pin-row orientations also need a pad-number-to-label assembly cross-check before fabrication. The user's earlier overall module measurement is approximately 61 x 37 mm; exact hole-center spacing, hole diameter, and the relationship between the connector and module outline still need a reliable dimensioned reference. The current PCB only provides the 1x8 electrical connector and is not yet mechanically aligned to the TFT mounting holes.
7. Four-button physical footprint fit, 5V load/transient capacity, 3.3V regulator load/temperature, and board temperature rise remain unverified.
8. Gerber and Excellon manufacturing outputs have not been generated.

## Status

Subsequent candidate cleanup has been applied after the last archived DRC: LCD_MOSI was moved to a lower B.Cu corridor with a direct approach into J3 pad 17; MIC_SCK and MIC_WS routes were separated around the MIC_SD transition; and the LCD_CS B.Cu-to-F.Cu transition was moved left of the LCD_DC local route. These newer edits require a fresh native KiCad DRC and are not yet validated.

Keep this PCB as a proposal only. It is not approved for fabrication. The proposal's custom static geometry and non-GND connectivity checks are clear, but KiCad native DRC has not been run and GND zone is unfilled. Preserve the `main` baseline until electrical, mechanical, and native DRC checks are complete.
