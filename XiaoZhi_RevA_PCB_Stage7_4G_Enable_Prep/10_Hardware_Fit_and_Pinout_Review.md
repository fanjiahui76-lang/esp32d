# Rev A.6 hardware fit and pinout review

Date: 2026-12-13
Branch: proposal/jlx-out-plus5mm
Scope: uploaded module photos, seller drawings, footprints, PCB pad numbering, and netlist. Native DRC results are recorded in 11_KiCad_10_Native_DRC_Review.md.

## GMT020-02-8P TFT

- Uploaded module photos show an 8-pin single-row connector labeled BL, CS, DC, RST, SDA, SCL, VCC, GND.
- The same module has four corner mounting holes; the user supplied an overall outline of approximately 61 × 37 mm.
- PCB J_LCD pad order matches the module: BL, CS, DC, RST, MOSI/SDA, SCLK/SCL, 3V3, GND.
- PCB has the electrical 1×8 connector but no verified four-hole mounting pattern.
- Open: exact hole-center coordinates, hole diameter, edge offsets, and mounting-hole-to-header relationship. Do not add guessed holes.

Photo references: esp32/736bb086141f3aa88d3da0129d750ee7.jpg, esp32/b090e881cabdfc8bc37eab0af4263dd1.jpg, esp32/c31764a6d51e300712da7e9445d05c28.jpg.

## INMP441 microphone module

- Labelled-side photo shows two columns of three terminals. Left column top-to-bottom: L/R, WS, SCK. Right column top-to-bottom: GND, VDD, SD.
- J_MIC is a 3-column × 2-row 2.54 mm footprint, with 8.00 mm spacing between pad rows.
- To align the physical terminal order to the current J_MIC pad geometry, install the module rotated 90° counterclockwise when viewed from the labelled side.
- Confirmed pad map: pad1=GND, pad2=VDD/+3V3_DEV, pad3=SD/MIC_SD, pad4=L/R tied to GND, pad5=WS/MIC_WS, pad6=SCK/MIC_SCK.
- MIC_SCK was rerouted through a lower B.Cu corridor to avoid MIC_SD/MIC_WS transition congestion; VDD is connected to +3V3_DEV.
- The round module mechanical fit and pin root positions still need a 1:1 check.

Photo references: esp32/0ea03582cfc270da40c80262a10df9fb.jpg, esp32/2d1c1cee5fd41ac3e5176669b6d97232.jpg, esp32/f791adcba17d1c96caf45954891ee301.jpg.

## MAX98357A amplifier module

- Labelled-side photo shows the 7-pin row from left to right as LRC, BCLK, DIN, GAIN, SD, VIN, GND.
- Install the physical module rotated 180° relative to the labelled-side photo.
- With this orientation, J_AMP PCB pad1–pad7 map to GND, VIN/+3V3_DEV, SD/+3V3_DEV, GAIN/GND, DIN, BCLK, LRC.
- VIN and SD are both connected to +3V3_DEV; 3.3V routing connects both supply pads and feeds INMP441 VDD.
- Mark pad1 clearly in the assembly drawing and verify against the actual board before soldering.

Photo references: esp32/4eeb232d975972d44cb6237115200245.jpg, esp32/e41a5818761b54e05ad3d2e2fc3b53cf.jpg.

## ML307R carrier

- Seller documentation lists approximately 24.2 × 20 × 6 mm module envelope, 2.54 mm pin pitch, and two 6-pin rows.
- The pinout diagram shows BAT/EN/RXD/TXD/GND/+5V on one row and BOOT/NET/USB_DN/USB_DP/GND/+5V on the other.
- Current footprint uses a 2×6 layout, 2.54 mm pitch, and 21.5 mm row-to-row spacing; pad numbering agrees with the seller pinout table.
- Physical fit still needs a 1:1 print or assembled-hole check.

Photo references: esp32/3604a271bf8189bceaa29d38292e8980.jpg, esp32/97ec72021c3e1390afb69c286ceb8870.jpg, esp32/a550fa7e93282db86e4f5438b1e7ecf1.jpg.

## Four added tactile buttons

- Final functions: VOL_UP=GPIO13, VOL_DOWN=GPIO14, TEXT_UP=GPIO38, TEXT_DOWN=GPIO39. Existing ESP32 BOOT and RST remain separate.
- PCB assigns pad1 to the signal and pad3 to GND; pads2 and 4 are NC duplicate contacts based on the present switch-contact model.
- Footprint is provisional: 6.0 × 5.0 mm pin-root spacing and 1.3 mm drill. Verify lead diameter and internal contact pairing before manufacture.

## LX-LBCE1

- Seller's annotated diagram and user photos support pad identity: pad1=5V+, pad2=5V−/GND, pad3=B+, pad4=B−.
- Overall module size is 26 × 19 mm and B+ to B− center spacing is marked 17.00 mm.
- Exact four terminal centers and drill sizes are not dimensioned. Keep the four-pad library footprint PRELIM and separate from J_LX_OUT.
- J_LX_OUT is pad1=+5V_SYS, pad2=GND. Wire-hole fit/current capacity remain unverified.

## Manufacturing and electrical limits

- Selected transition vias are 0.50 mm copper diameter and 0.30 mm drill, with 0.10 mm annular ring. The KiCad project minimums are set accordingly.
- JLCPCB's published two-layer capabilities allow small vias; 0.20 mm drill with a via diameter below 0.45 mm may require an extra-cost process option. Confirm the actual order option and quote before fabrication.
- DRC is geometric validation only. Sustained/peak current, regulator temperature, voltage drop, and assembled behavior remain untested.

## Release status

Latest KiCad 10.0.8 native DRC (run #94): 0 copper/geometric errors, 0 unconnected pads, 0 footprint errors, and 2 local footprint-library mismatch warnings (J3, R_EN1). The GND zone was refilled in the temporary CI review copy, not saved into the source board. No native schematic/ERC is available. Gerber/Excellon preview was generated (16-file artifact) but is not a fabrication release. The proposal remains NOT FOR FABRICATION.