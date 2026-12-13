# LX-LBCE1 preliminary KiCad footprint — evidence and assumptions

## Scope

This is a **provisional mechanical footprint** for the blue USB-C LX-LBCE1 module, using the 26 x 19 mm product variant. It is deliberately separate from the main PCB placement. It is not a production-frozen footprint.

## Source information used

- Seller's annotated terminal image: `6d324a1fb2fcbb3bb32a70d659526d01.jpg`. It labels the left terminal in the 5V row as 5V input/output negative and the right terminal as 5V input/output positive. It labels the lower battery terminals B+ on the left and B- on the right.
- Seller's dimension image: `40b39b8c098c7f3cf6050434d5374742.jpg`. It shows the 26.00 x 19.00 mm outline, 17.00 mm B+ to B- center spacing, and a 6.00 mm reference at the B- / right-edge side.
- The seller image also shows 5.50 mm and 7.97 mm reference dimensions. Their extension lines do not unambiguously terminate at the four wire-pad centers, so they are retained as reference values rather than forced into pad-center coordinates.
- User's actual-module photos in the repository (including `ddda278ae6076e689cadc98b505de239.jpg` and `80e180fe60781206b87424672a0a17cd.jpg`) show the blue LX-LBCE1 board and its terminal markings/wiring. These support identifying the module variant, but do not replace a dimensioned mechanical drawing.
- The main-board two-wire interface remains separate: `J_LX_OUT` pin 1 = `+5V_SYS`, pin 2 = `GND`. The four-pad module footprint is not inserted into the main PCB.

## Coordinate convention

Origin is the geometric center of the 26 x 19 mm board envelope. +X goes right; +Y goes toward the lower edge in the footprint view. The USB-C edge is at the -Y end. Pad centers below are working coordinates derived from seller dimensions and visual alignment, not direct caliper measurements.

| Pad | Physical terminal | X from left edge (mm) | Y from top edge (mm) | Local X (mm) | Local Y (mm) |
|---|---|---:|---:|---:|---:|
| 1 | Right-hand 5V terminal | 24.80 | 2.40 | 11.80 | -7.10 |
| 2 | Left-hand 5V terminal | 1.00 | 2.40 | -12.00 | -7.10 |
| 3 | Lower-left battery terminal | 3.00 | 17.00 | -10.00 | 7.50 |
| 4 | Lower-right battery terminal | 20.00 | 17.00 | 7.00 | 7.50 |

The B+ / B- horizontal separation is 17.00 mm. The B- location uses the 6.00 mm right-edge reference as a center-to-edge interpretation. The 5V and battery terminal rows are kept separate to preserve the two-dimensional arrangement shown in the source images.

## Electrical identity and pad numbering

The seller's annotated terminal image identifies the left 5V terminal as negative and the right 5V terminal as positive. With the footprint oriented USB-C edge toward -Y, the numbering in this footprint is:

- **Pad 1 = 5V+** (right-hand 5V terminal).
- **Pad 2 = 5V- / GND** (left-hand 5V terminal).
- **Pad 3 = B+** (lower-left battery terminal).
- **Pad 4 = B-** (lower-right battery terminal).

The earlier statement in this file that reversed pad 1 and pad 2 was an editing error. It is corrected here. This mapping resolves the documentation contradiction; it does not certify the estimated hole coordinates or hole sizes.

## Pad geometry

The seller images show wire-solder terminals with plated holes, but do not dimension the hole or copper diameter. This draft uses 2.60 mm copper pads with 1.20 mm drills as placeholders. These are **estimated**, not published dimensions.

## What is supported and what remains provisional

**Supported by seller images:** 26 x 19 mm board envelope; 17.00 mm B+ to B- center spacing; 6.00 mm reference used for the B- right-edge interpretation; terminal polarity/labels listed above.

**Still estimated or interpreted:** exact XY centers of all four holes; whether the 6.00 mm reference is measured to the B- hole center; the exact pad-row Y positions; all pad diameters and drill sizes; detailed side notches and component keep-outs. The 5.50 mm and 7.97 mm dimension arrows are not clear enough to constrain pad centers.

## Integration status

- Footprint file is in the project custom library as `LX-LBCE1_26x19_PRELIM`.
- It has **not** been placed into the main `.kicad_pcb`.
- No power nets are assigned to these four pads in the main PCB.
- Keep the footprint marked PRELIM until the pad centers and drill sizes are checked against a dimensioned drawing or a physical 1:1 fit check.
- This does not resolve 5V boost current/transient validation, 3V3 regulator thermal/load checks, schematic absence, routing, ground zones, ERC/DRC, or manufacturing outputs.
- Do not send this revision to fabrication.
