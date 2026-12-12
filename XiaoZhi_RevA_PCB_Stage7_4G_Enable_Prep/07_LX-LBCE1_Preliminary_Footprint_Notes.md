# LX-LBCE1 preliminary KiCad footprint — evidence and assumptions

## Scope

This is a **provisional mechanical footprint** for the blue USB-C LX-LBCE1 module, using the 26 x 19 mm product variant. It is deliberately separate from the main PCB placement. It is not a production-frozen footprint.

## Source information used

- Seller dimension image: overall module envelope 26.00 x 19.00 mm.
- Seller dimension image: B+ to B- terminal center spacing 17.00 mm.
- Seller dimension image: 6.00 mm reference at the B- / right-edge side. For this draft, this is interpreted as the B- pad center to right board edge.
- Seller product image labels the four wire pads as 5V input/output negative, 5V input/output positive, battery positive (B+), and battery negative (B-).
- User's later photographs show the actual blue USB-C module from both sides with a ruler alongside the long edge. They are consistent with the 26 x 19 mm module and confirm that the terminals must be treated as two-dimensional locations, not collapsed onto one line.
- The user's earlier correction that the 5V terminal positions and B- are offset in two dimensions is retained.
- The seller image also shows 5.50 mm and 7.97 mm reference dimensions. Their extension lines do not unambiguously terminate at the four wire-pad centers, so they are preserved as reference values rather than incorrectly forcing them into pad-center coordinates.
- The original electrical netlist defines J_LX_OUT pin 1 as +5V_SYS and pin 2 as GND. The full-module reference footprint therefore numbers pad 1 as 5V+ and pad 2 as 5V- to remain consistent with that interface.

## Coordinate convention

Origin is the geometric center of the 26 x 19 mm board envelope. +X goes right; +Y goes toward the lower edge in the footprint view. The four pad centers below are working coordinates derived from the seller image and visual alignment, not direct caliper measurements.

| Pad | Net / marking | X from left edge (mm) | Y from top edge (mm) | Local X (mm) | Local Y (mm) |
|---|---|---:|---:|---:|---:|
| 1 | 5V+ (input/output +) | 24.80 | 2.40 | 11.80 | -7.10 |
| 2 | 5V- (input/output -) | 1.00 | 2.40 | -12.00 | -7.10 |
| 3 | B+ | 3.00 | 17.00 | -10.00 | 7.50 |
| 4 | B- | 20.00 | 17.00 | 7.00 | 7.50 |

The B+ / B- horizontal separation is 17.00 mm. The B- location uses the 6.00 mm right-edge reference as a center-to-edge interpretation. The two 5V pads and the battery pads are kept as separate rows, preserving the two-dimensional offset shown in the source images.

## Pad geometry

The seller images show wire-solder terminals with plated holes, but do not dimension the hole or copper diameter. This draft uses 2.60 mm circular copper pads with 1.20 mm drills as a conservative placeholder. These are **estimated**, not published dimensions.

## What is frozen and what is not

**Evidence-backed envelope:** 26 x 19 mm.

**Evidence-backed electrical identity:** pad 1 = 5V-, pad 2 = 5V+, pad 3 = B+, pad 4 = B-.

**Dimension-derived constraint:** B+ to B- center distance = 17.00 mm.

**Interpretation / estimate:** exact pad centers for the four holes; the 6.00 mm reference is treated as B- center to right edge; 5V pad row Y; all pad diameters and drill sizes; detailed side notches and component keep-outs.

## Integration status

- Footprint file is added to the project custom library as `LX-LBCE1_26x19_PRELIM`.
- It has **not** been placed into the main .kicad_pcb yet.
- No power nets have been connected to it yet.
- This does not resolve 5V boost current/transient validation, 3V3 regulator thermal/load checks, schematic absence, routing, ground zones, ERC/DRC, or manufacturing outputs.
- Do not send this revision to fabrication. The footprint must remain marked PRELIM until checked against a dimensioned drawing or a physical 1:1 fit check.
