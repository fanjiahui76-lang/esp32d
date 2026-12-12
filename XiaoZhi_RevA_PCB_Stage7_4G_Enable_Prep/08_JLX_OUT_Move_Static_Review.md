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

The complete proposal PCB is not limited to the J_LX_OUT move. It also contains these separate changes relative to the main baseline:
1. ML307R footprint reference corrected from `J4G` to `J_4G`, matching the netlist reference.
2. The MAX98357A `+3V3_DEV` branch was rerouted from one 0.25 mm diagonal segment to a three-segment 0.80 mm route: (20,25) -> (20,27) -> (15.46,27) -> (15.46,29).
3. The `KEY_TEXT_UP` and `KEY_TEXT_DOWN` routes were replaced with shorter local routes and four vias instead of the former long perimeter routes. The current net names remain `KEY_TEXT_UP` and `KEY_TEXT_DOWN`; no BOOT/RST function was added to these buttons.

These are proposed routing/layout changes, not proof of electrical performance or full-board clearance compliance.

## Local geometry review (not native DRC)

Calculated from the proposal PCB coordinates:
- J_LX_OUT pad 1 (+5V_SYS) to the nearest different-net track found nearby: approximately 1.805 mm copper-edge clearance to MIC_WS on F.Cu.
- J_LX_OUT pad 2 (GND) to the nearby +5V_SYS B.Cu track: approximately 0.940 mm copper-edge clearance.
- Pad copper remains inside the 90 x 60 mm board outline.
- No other footprint pads were found within 5 mm center-to-center of either J_LX_OUT pad.

These are local geometric calculations only. They do not replace KiCad native DRC.

## Confirmed four-button plan

- Existing ESP32 BOOT and RST functions remain separate and unchanged.
- Added buttons: volume up, volume down, text scroll up, and text scroll down.
- Current mapping: VOL_UP=GPIO13, VOL_DOWN=GPIO14, TEXT_UP=GPIO38, TEXT_DOWN=GPIO39.
- Current netlist mapping: SW1=TEXT_UP, SW2=TEXT_DOWN, SW3=VOL_UP, SW4=VOL_DOWN. Each switch signal is assigned to pads 1/2 and GND to pads 3/4.
- An earlier breadboard reference image shows an older optional-key mapping. The final user-confirmed mapping above and the current netlist take precedence over that historical prototype image.
- Physical switch lead diameter and internal contact orientation remain provisional until the switch footprint is matched to the actual component.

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

Keep this PCB as a proposal only. It is not approved for fabrication. Preserve the `main` baseline until electrical, mechanical, and native DRC checks are complete.
