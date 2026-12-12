# Latest routing change log — 2026-12-12

Branch: `proposal/jlx-out-plus5mm`
Purpose: record candidate routing changes after the archived KiCad DRC run.

## Candidate routing changes applied

### LCD_MOSI

- The earlier path along the LCD connector pad row was removed because it crossed the adjacent LCD_SCLK pad and crossed the three amplifier I2S bus tracks on B.Cu.
- A lower B.Cu corridor was used instead, with the final segment approaching J3 pad 17 vertically rather than running along the 22-pin header row.
- Path waypoints: (57.27,55) -> (57.27,57) -> (19.27,57) -> (19.27,27) -> (28.8,27) -> (28.8,37.2) -> (42.7,37.2) -> (42.7,42.7).
- The route has not yet been certified by the latest native DRC.

### MIC I2S transition routing

- MIC_SCK's final F.Cu approach was moved left of the MIC_SD via: the long F.Cu segment now terminates at (36.5,22.5), then connects to its transition via at (36.5,21).
- MIC_WS retains its F.Cu route to the via at (39,21.5), but its former congested B.Cu meander was replaced by a right-side B.Cu route to (44,15), followed by an F.Cu approach above the J1 header row to J1 pad 4 at (37.62,17.3).
- The intent is to separate the via pads from neighboring MIC_SD/MIC_SCK/MIC_WS copper. The new routes still require a native DRC check for via clearance and header pad clearance.

### LCD_CS transition routing

- The LCD_CS transition via was moved from (54,50.5) to (48,50.5), left of the LCD_DC B.Cu meander.
- The new F.Cu path runs below the LCD connector's pad row and approaches J3 pad 7 at (68.1,42.7).
- The change is a candidate route only; the horizontal F.Cu segment must be checked against LCD_BL and LCD_RST by the next native DRC.

## Do not release

- KiCad native DRC for the newest commit has not yet been reviewed.
- The GND zone must be refilled and inspected; J_4G GND and switch GND connections remain a priority.
- The native schematic/ERC remains absent.
- TFT mounting holes, tactile switch lead fit/contact grouping, INMP441 orientation and MAX98357A pad order remain to be mechanically/electrically verified.
- Power transient capability and thermal rise remain unverified.
- Gerber and Excellon are not generated.

The proposal PCB remains NOT FOR FABRICATION.
