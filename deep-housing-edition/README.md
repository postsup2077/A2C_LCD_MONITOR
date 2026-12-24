# Apple IIc LCD Monitor: Deep Housing Edition

Print files, CAD files and model source for two monitors that share almost every part:

- **4:3** : the generic 8 inch 4:3 IPS kit (1024 x 768) used in the HDMI-Friendly builds
- **16:9 one-off** : an 8 inch 16:9 panel, AT080TN64 class (192.6 x 116.8 x 6.4 mm, 800 x 480)

Both use the same 16 mm tall driver board and the same five-button board (POWER, MENU, +, -, SOURCE).

> **Status: not yet test printed.** Every part here was checked in the model only. Dry-fit one full set before printing a batch, and have someone qualified check the design before it is used.

Original enclosure design by **arjen cnx** ([Printables model 1464216](https://www.printables.com/model/1464216), CC0). Modifications by **Jon Milano**, released under CC0 1.0 like the original.

## What changed from the HDMI-Friendly edition

| Change | Where |
|---|---|
| Housing is 26 mm deep inside (was 18), so the 16 mm driver board fits with no spacer frame | Bezel |
| All four back lid screws are M3 x 8 into M3 heat-set inserts (was 2x M3 and 2x M2) | Bezel, back lid |
| Hinge line raised 8 mm so the deeper housing still folds flat | Base, side panels |
| Hinge screws are M4 x 60 | No part change, see hardware |
| Back lid tabs re-spaced for this kit's button board, with a peg under each tab and two standoffs | Back lid |
| Cable runway: floor built into the base, one-piece cover held by two screws, no snap tabs | Base, runway cover |

## What to print

One monitor needs one bezel plus the shared parts.

| Part | File | Fits |
|---|---|---|
| Bezel, 4:3 | `4x3/stl/display-bezel-4x3-deep-rev-1.stl` | 4:3 only |
| Bezel, 16:9 | `16x9-one-off/stl/display-bezel-16x9-deep-rev-2.stl` | 16:9 only |
| Back lid | `shared-parts/stl/back-lid-16x9-m3-buttons-rev-2.stl` | Both |
| Base | `shared-parts/stl/display-base-raised-hinge-rev-2.stl` | Both |
| Side panel, left | `shared-parts/stl/base-side-panel-left-raised-hinge-rev-1.stl` | Both |
| Side panel, right | `shared-parts/stl/base-side-panel-right-raised-hinge-rev-1.stl` | Both |
| Runway cover | `shared-parts/stl/cable-runway-cover-screwed-rev-1.stl` | Both |
| Tensioner knob, print 2 | `shared-parts/stl/tensioner-knob-m4-rev-42.stl` | Both, unchanged from the HDMI-Friendly edition |

The back lid file keeps "16x9" in its name because it was drawn for that build first. It is the same lid for both.

Not used any more: the spacer frame, the extended side panels, and the rev 59 runway cover and floor. The rev 59 runway parts do not fit the new base.

### Print orientation

No part needs supports in the model.

- Bezel: front face down
- Back lid: outside face down
- Base: plate down
- Runway cover: top face down

`print-set-*-plate-1/2/3.3mf` in each bezel folder lay a full set out on a 256 x 256 mm bed.

## Hardware per monitor

| Qty | Item | Where |
|---|---|---|
| 4 | M3 x 8 screw | Back lid to bezel |
| 4 | M3 heat-set insert | Bezel posts. Hole is 4.5 mm across and 12 mm deep. Set flush with the post top. |
| 2 | M3 x 8 screw | Button board to the lid standoffs, driven into the plastic (2.6 mm pilot) |
| 2 | M3 x 8 socket cap screw | Runway cover, driven into the base from its back edge (2.8 mm pilot) |
| 2 | M4 x 60 socket head screw | Hinge, through the knobs |
| 2 | M4 heat-set insert | Bezel hinge barrel, set about 3 mm in |
| 2 | Nylon washer, 20 mm, M4 hole, 1 mm thick | Hinge thrust washers |
| as before | M3 screws | Side panels to base, as in the stock build |

Double sided foam tape holds the panel in the bezel and the driver board on the panel's back, as before.

## Assembly notes

- **Runway cover:** slide it in from the back edge under the lips, then fit the two screws. They run along the print layers with little plastic around them, so snug them and stop.
- **Button board:** switches face the lid, POWER lowest and SOURCE highest, cable socket toward the middle of the housing. The mounting holes are a little larger than the screws, so center the pegs over the switches before tightening.
- **Driver board:** keep it out of a strip about 40 mm wide along the button board's side wall, from the lid's bottom edge to mid height. It has about 1.6 mm under the lid on the 16:9 build and more on the 4:3 build.
- **Hinge:** the bezel corners pass the hinge knuckles with about 0.1 mm in the model. Sand lightly if it binds.
- **Fold range:** about 10 degrees forward to flat on the base.

## Sizes that are still guesses

| Item | Drawn as | Why it matters |
|---|---|---|
| Switch plunger height above the board | 3.4 mm, from calipers. This switch type is often 4.3 mm. | Pegs rest 1.4 mm above a 3.4 mm plunger, 0.5 mm above a 4.3 mm one. If buttons feel vague, add tape to the peg tips. |
| Button board mounting holes | 9.3 and 55.3 mm above POWER, 3.9 mm across, read from a photo | Standoff positions |
| Runway cover sliding gap | 0.25 mm a side | May need light sanding |
| 4:3 panel | 183 x 141 x 3.5 mm, sized to the stock pocket, not measured | The pocket takes a panel up to about 7.5 mm thick |
| 16:9 picture area | Datasheet values | Window position |

A cheap first test: print the runway cover and the back 30 mm of the base, cut in the slicer, to try the slide and the screw bite.

## Folders

- `shared-parts/` : STL and STEP for the parts both monitors use
- `4x3/` and `16x9-one-off/` : each bezel as STL and STEP, a full-assembly STEP, and 3MF print plates
- `cad-source/` : the parametric model source for each design, as plain text, with the stock files it imports. The `.stl.txt` files there are the stock meshes in the modeling tool's own text encoding, not printable STLs.
- `pictures/` : a render of each assembly

### About the CAD files

- STEP files are in millimetres.
- The base has no STEP file. It is built on the stock base mesh, which cannot be written as STEP, so it is STL only and is left out of the full-assembly STEP files, as are the knobs.
- The bezel STEP files were converted from the stock STL. A CAD program may close some very thin walls on import. The STL files are the reference for printing.
- There are no dimensioned 2D drawings in this package.
