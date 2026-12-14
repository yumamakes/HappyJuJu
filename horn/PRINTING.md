# Phone horn stand: printing instructions

Two parts: the **body** (cradle, horn and rocker) and the **base** (saddle).
Sized for an iPhone 18 Pro Max (78.0 x 163.4 x 8.75 mm); smaller phones fit too.
Nothing here has been test-printed yet. Treat the first print as the fit test.

## Files

- `phone_horn_stand_body_print_orientation.stl`: body, already lying on its side for printing
- `phone_horn_stand_body.stl`: body, upright as used
- `phone_horn_stand_base.stl`: base, upright as used and as printed

## Filament

**PLA** (Bambu PLA Basic or PLA Matte) is the recommendation.

- It is the stiffest of the easy filaments, and a stiff, hard horn wall reflects sound best.
- It prints accurately, which matters for the rocker teeth.
- Use PETG instead only if the stand will sit in a hot car or in direct sun, where PLA softens.
- Avoid ABS, ASA and PMMA ("acrylic"). The A1 is an open-frame printer and these warp without an enclosure.
- Avoid silk PLA: weaker layer bonding and less accurate teeth.

Rough usage: about 250-300 g for both parts. The slicer will give the exact figure.

## Printer setup (Bambu Lab A1)

- Nozzle: 0.4 mm (stock)
- Plate: Textured PEI, clean and dry, no glue needed for PLA
- Both parts fit the 256 mm bed together, but print the base first as the fit test.
- Filament preset: "Bambu PLA Basic" (or the generic PLA preset). Keep its temperatures; the preset runs about 220 C nozzle and 65 C on the textured plate.

## Body

Process preset: **0.20mm Standard @BBL A1**, then change:

| Setting | Value | Why |
|---|---|---|
| Orientation | On its side, as in the print-orientation STL | No supports; horn walls come out smooth along the sound path |
| Supports | Off | Internal overhangs are all short bridges (up to about 30 mm) |
| Wall loops | 4 | Makes the 3 mm horn walls solid, so they do not buzz |
| Top / bottom shell layers | 5 / 5 | Stiff side walls over the horn channel |
| Sparse infill | 15 %, gyroid | Only the thick sections have any infill |
| Brim | Outer brim, 5 mm | The part is 82 mm tall on a truss-shaped footprint |
| Seam | Aligned | Keeps the seam off the rocker teeth where possible |
| Outer wall speed | 100 mm/s or lower | Cleaner teeth and channel |

Size on the plate: about 118 x 119 mm, 82 mm tall.

## Base

Process preset: **0.12mm Fine @BBL A1**, then change:

| Setting | Value | Why |
|---|---|---|
| Orientation | As imported, flat side down | No supports needed |
| Supports | Off | |
| Wall loops | 3 | |
| Top / bottom shell layers | 7 / 5 | Solid skin under the saddle teeth |
| Sparse infill | 20 %, gyroid | |
| Brim | None | Large flat footprint |

The fine layer height is for the saddle: its teeth are only 1.6 mm from peak to valley
and lie on a nearly horizontal curve, so thick layers would turn them into steps.
If you prefer, keep 0.20 mm and use variable layer height on the saddle area only.

Size on the plate: 95 x 130 mm, 29 mm tall.

## Fit and adjustment

- Clearance between the teeth is 0.3 mm, and 0.4 mm per side between the body and the base cheeks.
- The body should drop into the saddle and click between five positions: 55, 60, 65, 70 and 75 degrees.
- Too tight: lightly sand the body's teeth, or set "X-Y hole compensation" / "X-Y contour compensation" to -0.05 mm and reprint the base.
- Too loose or it will not hold an angle: reprint the base with X-Y contour compensation of +0.05 mm.
- Remove the brim from the body cleanly around the teeth; leftover brim is the most likely cause of a bad fit.

## Using it

- Set the phone on the ledge and let it slide into the back corner. The speaker then sits over the horn throat.
- The charging cable goes down through the centre slot and out along the channel in the base, front or back.
- The front lip is 3 mm, so the bottom edge of the screen stays reachable.
