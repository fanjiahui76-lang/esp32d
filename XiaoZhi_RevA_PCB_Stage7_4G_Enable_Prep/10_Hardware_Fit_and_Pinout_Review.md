# Rev A.6 hardware fit and pinout review

Date: 2026-12-12
Branch: `proposal/jlx-out-plus5mm`
Scope: repository photos, seller drawings, footprints, PCB pad numbering, and netlist. This is a static engineering review, not KiCad native DRC.

## Hardware evidence checked

### GMT020-02-8P TFT

- The uploaded module photos show an 8-pin single-row connector labeled BL, CS, DC, RST, SDA, SCL, VCC, GND.
- The same physical module has four mounting holes near its corners.
- The user previously supplied an overall module size of approximately 61 x 37 mm. The current PCB has the 1x8 electrical header but no verified four-hole mounting pattern.
- The header signal order in the netlist is BL, CS, DC, RST, MOSI/SDA, SCLK/SCL, 3V3, GND, which matches the labels on the module.
- Still open: exact hole-center coordinates, hole diameter, edge offsets, and the mounting-hole-to-header relationship. Do not add guessed holes to the main board.

Photo references: `esp32/736bb086141f3aa88d3da0129d750ee7.jpg`, `esp32/b090e881cabdfc8bc37eab0af4263dd1.jpg`, `esp32/c31764a6d51d300712da7e9445d05c28.jpg`.

### INMP441 microphone module

- The uploaded round-module photos show six labeled solder terminals: L/R, WS, SCK, GND, VDD, and SD.
- The current library footprint is arranged as two rows of three pads, with 2.54 mm pitch within each row and 8.00 mm between rows; the PCB placement is at 0°.
- The physical photo appears to show two columns of three terminals. The module can be rotated during assembly, but the exact rotation and the physical pad-to-footprint numbering have not yet been proven from a clear top-view orientation reference.
- The netlist assigns J_MIC pads 1–6 as VDD, GND, SD, SCK, WS, and L/R respectively. Do not renumber or rotate this footprint solely from an ambiguous rear-side photo.

Photo references: `esp32/0ea03582cfc270da40c80262a10df9fb.jpg`, `esp32/2d1c1cee5fd41ac3e5176669b6d97232.jpg`, `esp32/f791adcba17d1c96caf45954891ee301.jpg`.

### MAX98357A amplifier module

- The uploaded purple module is marked MAX98357A, 4–8 ohm / 3W and has a single 7-pin row at 2.54 mm pitch.
- The component-side photo labels the row, from one photographed end to the other, as LRC, BCLK, DIN, GAIN, SD, VIN, GND.
- The current PCB netlist maps J_AMP pads 1–7 as VIN, GND, SD, GAIN, DIN, BCLK, LRC. The footprint is placed at 0° with pad 1 at the left end, so its left-to-right net order is VIN, GND, SD, GAIN, DIN, BCLK, LRC.
- Reversing the photographed module order gives GND, VIN, SD, GAIN, DIN, BCLK, LRC. The first two pads are still swapped relative to the current footprint/netlist. Therefore a simple 180-degree rotation is not sufficient to prove a match.
- Keep J_AMP orientation and net numbering unchanged for now. The connector pad 1/pad 2 physical mapping must be reconciled against a clear module-side pin-number drawing or verified continuity before the PCB footprint is frozen.

Photo references: `esp32/4eeb232d975972d44cb6237115200245.jpg`, `esp32/e41a5818761b54e05ad3d2e2fc3b53cf.jpg`.

### ML307R carrier

- Seller documentation lists approximately 24.2 x 20 x 6 mm module envelope, 2.54 mm pin pitch, and two 6-pin rows. The pinout diagram shows BAT/EN/RXD/TXD/GND/+5V on one row and BOOT/NET/USB_DN/USB_DP/GND/+5V on the other.
- The current footprint uses a 2x6 layout, 2.54 mm pitch, and 21.5 mm row-to-row spacing. Its pad numbering agrees with the seller pinout table.
- Physical fit still needs a 1:1 print or assembled-hole check; seller outline size alone does not establish the exact pin-row center spacing.

Photo references: `esp32/3604a271bf8189bceaa29d38292e8980.jpg`, `esp32/97ec72021c3e1390afb69c286ceb8870.jpg`, `esp32/a550fa7e93282db86e4f5438b1e7ecf1.jpg`.

### Four added tactile buttons

- The final function mapping remains VOL_UP=GPIO13, VOL_DOWN=GPIO14, TEXT_UP=GPIO38, TEXT_DOWN=GPIO39.
- Existing ESP32 BOOT and RST remain separate.
- Current tactile footprint is explicitly provisional: 6.0 x 5.0 mm pin-root spacing, 1.3 mm drill, and 2.0 x 2.0 mm copper pads. The uploaded photo only shows the component top; lead geometry and contact pairing are not fully demonstrated by that view.

### LX-LBCE1

- Seller's annotated diagram and user photos support pad identity: pad1=5V+, pad2=5V-/GND, pad3=B+, pad4=B-.
- Overall module size is 26 x 19 mm and B+ to B- center spacing is marked 17.00 mm.
- Exact four terminal centers and drill sizes are not dimensioned; keep the 4-pad library footprint PRELIM and separate from the main board's J_LX_OUT two-wire input.

## Actions taken in this review

- Confirmed the TFT's four mounting holes from the uploaded photos and recorded the approx. 61 x 37 mm user-supplied outline in the stage checklist.
- Identified an assembly-orientation requirement for the MAX98357A 7-pin module relative to the current netlist numbering.
- Flagged the INMP441 physical six-terminal orientation for an explicit pad-to-label check.
- No unverified mechanical holes or electrical remappings were added to the PCB.

## Latest local copper-clearance sweep

A custom coordinate-based sweep was rerun on the latest proposal PCB blob `5dc0c54439017abd126ea090ea62129015938540`. It parsed 220 copper tracks, 17 vias, and 97 pads, checking different-net copper geometry against a 0.20 mm target.

- Different-net same-layer track-to-track pairs below 0.20 mm: **0**.
- Different-net via-to-track pairs below 0.20 mm: **0**.
- Different-net track-to-pad pairs below 0.20 mm: **0**.
- Different-net via-to-pad pairs below 0.20 mm: **0**.
- Different-net via-to-via pairs below 0.20 mm: **0**.
- Static pad connectivity graph: all non-GND nets are each one connected component. GND is intentionally excluded because the B.Cu GND zone remains unfilled.

The revised proposal moves the AMP_LRC transition, reroutes both text-button traces through gaps between ESP32 header pads, increases separation between 4G_EN and ML307_RXD, and improves local MIC/LCD via clearances with 0.40 mm via pads / 0.20 mm drills and 0.15 mm local neckdowns. The 4 tactile switches keep their confirmed functions; pads1/3 carry the signal/GND, while pads2/4 are NC duplicate contacts based on the current switch-contact model.

This scan is a custom coordinate-based diagnostic, not KiCad native DRC. It does not evaluate all KiCad objects, zones, keepouts, thermal reliefs, or board-house manufacturing constraints. Confirm 0.20 mm drilled vias and 0.15 mm traces are supported by the selected PCB manufacturer before fabrication.

## Release status

The proposal remains NOT FOR FABRICATION. KiCad native DRC/ERC, actual GND zone refill, native schematic, exact TFT mounting-hole coordinates, final INMP441 and amplifier assembly orientation, power/transient validation, and Gerber/Excellon generation remain open.
