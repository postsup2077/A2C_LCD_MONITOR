# Apple IIc 8-inch LCD Display: HDMI-Friendly Edition

![Clear PETG build with the generic 8 inch IPS kit](images/clear-build.jpg)

A community remix of **arjen cnx's** 3D-printed 8 inch LCD display for the Apple IIc.

- **Original design:** arjen cnx, [Printables model 1464216](https://www.printables.com/model/1464216), released as CC0 (public domain)
- **HDMI-Friendly modifications and build guide:** Jon Milano

Every part of the enclosure is arjen's work. This edition changes the cable routing so a video cable with a full-size plug, such as HDMI, can leave the back of the display and run down the middle of the base under a flush cover. arjen's original files are included unchanged so you can mix and match.

**Start with the build guide:** [Apple_IIc_LCD_HDMI_Friendly_Build_Guide.pdf](Apple_IIc_LCD_HDMI_Friendly_Build_Guide.pdf)

## Preview: Deep Housing Edition (not yet test printed)

A reworked set of parts is in [`deep-housing-edition/`](deep-housing-edition/). It has not been test printed, so the proven files remain the ones described below.

- Housing 26 mm deep inside, so a 16 mm tall driver board fits with no spacer frame
- Hinge raised 8 mm so the deeper housing still folds flat, with M4 x 60 hinge screws
- Four matching M3 x 8 back lid screws into M3 inserts
- Back lid tabs with pegs and standoffs for the kit's five-button board
- Cable runway with the floor built into the base and a one-piece cover held by two screws
- Bezels for the 8 inch 4:3 kit and for an 8 inch 16:9 panel. Every other part is shared between the two.

See [`deep-housing-edition/README.md`](deep-housing-edition/README.md) for the print list, hardware and the sizes that are still guesses. Its parts do not mix with the rev 57 base or the rev 59 runway cover and floor.

## What changed

| Part | File | Change |
|---|---|---|
| Display base | `display-base-cable-channel-rev-57.stl` | 24 mm center cable runway with an arched top and grooved walls. Original keyhole, underside cable canal and USB-C board cavity removed. |
| Runway cover (new) | `cable-runway-cover-rev-59.stl` | Slide-in cover, sits flush with the base. Pockets inside its rails take the floor's snap tabs. Replaces the rev 57 cover. |
| Runway floor (new) | `cable-runway-floor-rev-59.stl` | Snap-in floor, flush with the underside of the base, so cables are enclosed on all four sides. |
| Back lid | `back-lid-cable-arch-rev-45.stl` | 24 x 12 mm cable arch on the hinge edge. |
| Tensioner knob | `tensioner-knob-m4-rev-42.stl` | Bored for an M4 socket head screw. Print 2. |
| Spacer frame (optional) | `back-lid-spacer-6mm.stl` | 6.35 mm (1/4 in) frame to clear tall connectors. |
| Side panels (optional) | `base-side-panel-left/right-extended-rev-42.stl` | Deeper back wall, for use with the spacer. |

![Display base before and after](images/base-before-after.png)

![Runway cover](images/runway-cover.png)

## Runway update: rev 59

The runway cover and floor are now rev 59. The display base is unchanged at rev 57, so there is nothing to reprint there.

- Print `display-base-cable-channel-rev-57.stl`, `cable-runway-cover-rev-59.stl` and `cable-runway-floor-rev-59.stl` together.
- Assembly: slide the cover in from the bottom edge, flip the base over, lay the cables in, then press the floor straight down until its tabs snap into the cover. A finger notch at the bottom end of the floor lets you pry it back off.
- Both parts are 86.8 mm long and stop 1/4 inch short of the bottom edge of the base.
- The cover holds by light friction in the wall grooves.
- The build guide PDF still describes the earlier rev 57 cover and has no floor step. Follow this section for the runway parts.

## Folders

- `modified-by-Jon-Milano/` : the eight modified or new parts
- `original-by-arjen-cnx/` : arjen's nine original STLs, unchanged. The bezel always comes from here. `cable-hook`, `usb-c-dual-holder` and `base-cover` belong to arjen's original base and are not used with the modified base.
- `deep-housing-edition/` : the preview parts described above, with STL, STEP, 3MF plates and model source. Not yet test printed.

## Before you build

- **Suggested display:** a generic 8 inch 4:3 IPS kit (1024 x 768) with an HDMI / VGA / 2AV driver board, 12 V DC. arjen's Eyoyo S801H also works: desolder its tall connectors, or use the spacer and extended side panels.
- **Check your driver board's input voltage before powering it.** Many USB-C PD chargers do not offer 12 V and fall back to 9 V. See the voltage callouts in the guide.
- **Use a slim HDMI cable,** 4 mm thick or less. With the floor fitted, cable space is about 18 mm wide by 4.2 mm deep.
- **Check the runway fit before a full print.** Print the cover, the floor and the bottom 20 mm of the base first.

## License

Jon Milano's modified STL files and the build guide are released under [CC0 1.0](LICENSE) (public domain), the same terms as arjen's original design. Use them, change them and share them freely.

The guide is set in Print Char 21 and PR Number 3 by Kreative Korporation, embedded under their free use license. The fonts themselves are not covered by CC0.

## Credits

Thank you, arjen, for a great design and for giving it away.
