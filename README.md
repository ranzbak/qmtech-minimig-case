# Open AARS case (board v4.0)

3D-printable two-part case for the **Open AARS** (Adaptive Amiga Retro System) FPGA board,
**version 4.0** of the qmtech-minimig main board with the QMTECH Artix-7 XC7A100T core board.
Outside size 131.6 × 112.1 × 35.6 mm.
(The case for the v5 board is on the `main` branch.)

![Exploded view: tray, board and lid](docs/exploded-view.png)

*Exploded view: tray (bottom), v4 main board with the XC7A100T core board, lid (top).*

## What you need
| Item | Quantity | Notes |
|---|---|---|
| Printed tray and lid | 1 each | PLA or PETG, ≈ 38 g + 55 g |
| M3 × 16 screw, button head (ISO 7380) or socket head | 4 | inserted from below |
| M3 self-tapping screw (optional) | up to 5 | fixes the board to the inner standoffs |
| Rubber feet, up to Ø12.7 mm | 4 | stick into the Ø13 × 0.5 mm pockets |
| Clear acrylic (PMMA) rod Ø3 mm (optional) | 4 × ≈ 25 mm | light pipes for the 4 LEDs; cut to length, push into the holes |

Tools: 2 mm hex key for ISO 7380 button heads (2.5 mm for socket heads). Optional: 2.5 mm drill to clean the pilot holes,
a craft knife for the floppy knock-out.

## 1. Printing
1. Load `print/openaars-v4-case-tray.stl` and `print/openaars-v4-case-lid.stl` in your slicer.
   They are already oriented: **closed side on the bed, walls pointing up**. Do not rotate them.
2. Slicer settings (Prusa, Elegoo and similar printers with a 0.4 mm nozzle):
   - layer height 0.2 mm, 3 walls / perimeters, 15–20 % infill;
   - **supports off** — none are needed;
   - **elephant-foot compensation on** (≈ 0.1–0.2 mm): the name on the tray's bed side is 0.6 mm wide engraved lines.
3. Each part fits a 180 × 180 mm bed (Prusa MINI); print them one after the other.
4. Material: PETG handles the FPGA heat best; PLA is fine with the ventilation as designed.

## 2. Check the printed parts
1. Press the **Reset**, **OSD** and **User** tabs on the lid: they should flex and spring back.
2. Try the lid on the empty tray: it should slide over the lip on the tray with a light push.
   If it is too tight, lightly sand the outside of the tray lip.

## 3. Assembly
1. **Floppy port (DF1:, optional).** If your board has the DB-23 floppy connector (J7) fitted, remove the
   knock-out panel in the left wall of the lid first: push the panel's lower edge inwards, bend it back and forth
   until the thin hinge along its top edge breaks, cut the two small side bridges with a knife and trim the edges.
   Without the connector, leave the panel in place.
2. *Optional:* put the main board in the tray and fix it with self-tapping M3 screws in the
   5 inner standoffs (2 of them end up under the core board).
3. Plug the core board onto the main board.
4. Lay the board in the tray: the connectors drop into their openings in the tray wall.
5. Put the lid on: the lip on the tray aligns it, and the connectors fit into the openings in the lid.
6. Turn the case over and fit the 4 M3 × 16 screws: two go through the free mounting holes of the board
   (left side), two through the corner towers on the right. Tighten gently — they cut their own thread.
7. Stick the rubber feet into the 4 pockets.

Tip: if the case will be opened often, drill the lid's pilot holes out for M3 heat-set inserts.

## Features
- Front: `Mouse` and `Keyboard` (PS/2 mini-DIN), `Port 2` and `Port 1` (DE-9 joysticks, in a 1 mm recess).
- Back: `Power` (micro-USB), `DF0:` (microSD), `HDMI` and a ♫ note (audio).
- Left: `DF1:` knock-out panel for the optional DB-23 floppy connector (0.8 mm skin, 0.4 mm hinge line, two side bridges).
- Vent grille on the lid top over the FPGA (13 through-slots) and vents in both side walls.
- 4.2 mm free space above the FPGA cooler; the lid ceiling is 16.2 mm above the core board.
- Flex-tab buttons for **Reset** (SW1), **OSD** (SW2) and **User** (SW3), 18 mm long, labelled on the tab and marked with an engraved ring.
- Four Ø3 mm holes with guide tubes above the main board's LEDs (D4–D7: power, floppy, hard disk, user): push in clear Ø3 mm rods as light pipes.
- Opening above the core board's 6-pin JTAG header (J1): a Dupont JTAG cable plugs in with the lid closed.
  A 19.6 × 6.8 mm funnel narrows to a 16.6 × 3.8 mm guide shaft that ends 2.2 mm above the header and leads the plug onto the pins.
- Paperclip hole (Ø3 mm, with a guide tube) above the core board's PROG_B button (SW1), to reload the FPGA.
- The core board overhangs the main board at the back: the lid's back wall has relief channels (open at the
  bottom edge) for its PCB edge and its DC jack.
- Pocket in the tray floor for the coin-cell holder (BT1) on the underside of the board.
- "Open AARS" and the logo on top, "Open AARS" on the bottom; inside the lid a Guru Meditation box and the maker's name.

## Printability checks (done on the files in `print/`)
- Closed, manifold meshes (no open edges, flipped or zero-area triangles); volumes match the CAD within 0.03 %.
- Slice in OrcaSlicer on a 180 × 180 mm bed without warnings or supports
  (lid ≈ 55 g / 7 h 20 min, tray ≈ 38 g / 4 h 40 min at 2 walls, 20 % infill).
- Layer-by-layer width check: the walls, top and bottom are 2.0 mm, the lid lip 1.0 mm, the tray lip 0.9 mm,
  the back wall 1.1 mm along the core-board relief. Narrower on purpose: the knock-out panel (0.8 mm) and its hinge
  (0.4 mm), and the material between engraved letters (normal for engraved text).
- Interference check against the board's 3D model: no contact except the DB-23 connector with the knock-out panel,
  which is removed when that connector is fitted. The micro-USB connector's model is surfaces only, which the check
  cannot see; its outline sits centred in the `Power` opening with about 2 mm clearance all round.

## Files
| Path | Contents |
|---|---|
| `print/` | print-oriented STLs (use these) |
| `source/openaars-v4-case.sc` | SolidCraft design with the full parametric history |
| `source/openaars-v4-case.step`, `.3mf`, `-tray.stl`, `-lid.stl` | exports in the design's own orientation |
| `source/qmtech-minimig-v4-pcb.step` | the v4 board model the case was fitted to, in KiCad coordinates; the design places it at (−54.91, +155.09, +7) mm |
| `source/LiberationSans-Bold.ttf` | label font; keep it next to the `.sc` so the label sketches rebuild |
| `source/logo.svg` | the project logo as imported |
| `docs/exploded-view.png` | the picture above |
