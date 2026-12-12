# J_LX_OUT +5 mm proposal — static review

Date: 2026-12-12
Branch: proposal/jlx-out-plus5mm
Base board: XiaoZhi_RevA5_1_AMP3V3.kicad_pcb

## Exact PCB change

Compared with the base PCB, the proposal changes exactly two lines:
- J_LX_OUT footprint origin: (27.0000, 34.5000) -> (32.0000, 34.5000) mm.
- The +5V_SYS B.Cu segment start: (27.0, 33.23) -> (32.0, 33.23) mm.

All other PCB file lines are unchanged. The 2-pad footprint retains 2.54 mm pitch, 2.0 x 2.0 mm copper pads, and 1.2 mm drills. Pad 1 remains +5V_SYS; pad 2 remains GND.

## Local geometry review (not native DRC)

Calculated from the proposal PCB coordinates:
- J_LX_OUT pad 1 (+5V_SYS) to nearest different-net track found nearby: approximately 1.805 mm copper-edge clearance to MIC_WS on F.Cu.
- J_LX_OUT pad 2 (GND) to the nearby +5V_SYS B.Cu track: approximately 0.940 mm copper-edge clearance.
- Pad copper remains well inside the 90 x 60 mm board outline.
- No other footprint pads were found within 5 mm center-to-center of either J_LX_OUT pad.

These are local geometric calculations only. They do not replace KiCad's full DRC, which evaluates all board rules and objects.

## Important open issues before release

1. The B.Cu GND zone is defined with a 0.25 mm clearance and thermal settings, but the project status says it has not been refilled in KiCad. Ground connectivity and thermal reliefs therefore remain unverified.
2. KiCad native DRC/ERC have not been run in this environment. No pass status is claimed.
3. The project still has no native .kicad_sch schematic.
4. Button-function clarification from the user (2026-12-12): ESP32's existing BOOT and RST functions remain separate; the four added tactile buttons are VOL_UP, VOL_DOWN, TEXT_UP, and TEXT_DOWN. The existing netlist matches this plan: KEY_VOL_UP=GPIO13, KEY_VOL_DOWN=GPIO14, KEY_TEXT_UP=GPIO38, KEY_TEXT_DOWN=GPIO39. Do not remap these four buttons to BOOT/RST. BOOT is GPIO0 and ESP32 reset is EN; LCD_RST is a separate TFT reset signal. The current switch pad grouping is signal on pads 1/2 and GND on pads 3/4. Physical switch orientation and the actual fitted switch pin geometry still need final confirmation before fabrication.
5. LX-LBCE1 and J_LX_OUT footprints remain provisional; terminal/drill assumptions and the wire-hole fit are not production-frozen.
6. TFT connector-to-display mechanical alignment, switch contact pairing, current capacity, transient behavior, and thermal margins remain unverified.
7. Gerber and Excellon manufacturing outputs have not been generated.

## Status

The +5 mm J_LX_OUT placement is geometrically plausible in this local review and can remain a proposal. It is not approved for fabrication. Keep the original main branch unchanged until all electrical, mechanical, and native DRC checks are completed.


## Confirmed four-button plan

- Existing ESP32 BOOT and RST functions are retained separately; they are not part of the four added user-interface buttons.
- Added buttons: volume up, volume down, text scroll up, text scroll down.
- Current net assignments remain unchanged: VOL_UP=GPIO13, VOL_DOWN=GPIO14, TEXT_UP=GPIO38, TEXT_DOWN=GPIO39.
- Current PCB footprints assign each switch's pads 1/2 to its signal net and pads 3/4 to GND. This is a static file inspection, not a physical fit or electrical continuity test.
