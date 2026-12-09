# Open AARS case

3D-printable two-part case for the **Open AARS** (Adaptive Amiga Retro System) FPGA board
(qmtech-minimig main board with the QMTECH Artix-7 XC7A100T core board).
Outside size 112.6 × 104.6 × 35.6 mm.

![Exploded view: tray, board and lid](docs/exploded-view.png)

*Exploded view: tray (bottom), main board with the XC7A100T core board, lid (top).*

## What you need
| Item | Quantity | Notes |
|---|---|---|
| Printed tray and lid | 1 each | PLA or PETG, ≈ 32 g + 47 g |
| M3 × 16 screw, button head (ISO 7380) or socket head | 4 | inserted from below |
| M3 self-tapping screw (optional) | up to 4 | fixes the board to the inner standoffs |
| Rubber feet, up to Ø12.7 mm | 4 | stick into the Ø13 × 0.5 mm pockets |
| Clear acrylic (PMMA) rod Ø3 mm (optional) | 4 × ≈ 25 mm | light pipes for the 4 LEDs; cut to length, push into the holes |

Tools: 2 mm hex key for ISO 7380 button heads (2.5 mm for socket heads). Optional: 2.5 mm drill to clean the pilot holes.

## 1. Printing
1. Load `print/openaars-case-tray.stl` and `print/openaars-case-lid.stl` in your slicer.
   They are already oriented: **closed side on the bed, walls pointing up**. Do not rotate them.
2. Slicer settings (Prusa, Elegoo and similar printers with a 0.4 mm nozzle):
   - layer height 0.2 mm, 3 walls / perimeters, 15–20 % infill;
   - **supports off** — none are needed;
   - **elephant-foot compensation on** (≈ 0.1–0.2 mm): the logo and labels on the bed side are 0.6 mm wide engraved lines.
3. Print the parts one after the other (or side by side on a bed of at least 230 mm).
4. Material: PETG handles the FPGA heat best; PLA is fine with the ventilation as designed.

## 2. Check the printed parts
1. Press the **Reset** and **OSD** tabs on the lid: they should flex and spring back.
2. Try the lid on the empty tray: it should slide over the lip on the tray with a light push.
   If it is too tight, lightly sand the outside of the tray lip.

## 3. Assembly
1. *Optional:* put the main board in the tray and fix it with self-tapping M3 screws in the
   4 standoffs that will end up under the core board.
2. Plug the core board onto the main board.
3. Lay the board in the tray: the connectors drop into their openings in the tray wall.
4. Put the lid on: the lip on the tray aligns it, and the connectors fit into the openings in the lid.
5. Turn the case over and fit the 4 M3 × 16 screws: two go through the free mounting holes of the board
   (left side), two through the corner towers on the right. Tighten gently — they cut their own thread.
6. Stick the rubber feet into the 4 pockets.

Tip: if the case will be opened often, drill the lid's pilot holes out for M3 heat-set inserts.

## Features
- Vent grille on the lid top over the FPGA (13 through-slots) and vents in both side walls.
- 4.3 mm free space above the FPGA cooler (12 mm tall, measured from the core board); the lid ceiling is 16.3 mm above the core board.
- Flex-tab buttons for **Reset** (SW1, rear tab) and **OSD** (SW2, front tab), 18 mm long and hinged towards the left edge, each marked with an engraved ring.
- Four Ø3 mm holes with guide tubes above the main board's LEDs (D4–D7): push in clear Ø3 mm rods as light pipes.
- Opening above the core board's 6-pin JTAG header (J1): a Dupont JTAG cable plugs in with the lid closed.
  A 19.6 × 6.8 mm funnel narrows to a 16.6 × 3.8 mm guide shaft that ends 2.2 mm above the header and leads the plug onto the pins.
- Paperclip hole (Ø3 mm, with a guide tube) above the core board's PROG_B button (SW1), to reload the FPGA.
- Labels: `DF0:` (SD card), `Port 2` / `Port 1` (DE-9 joysticks), `Keyboard` / `Mouse` (PS/2), `Power` (USB-C), `HDMI` and a ♫ note (audio);
  "Open AARS" and the logo on top, "Open AARS" on the bottom.
- Inside the lid: a Guru Meditation box and the maker's name.

## Printability checks (done on the files in `print/`)
- Closed, manifold meshes (no open edges, flipped or zero-area triangles); volumes match the CAD within 0.02 %.
- Slice in OrcaSlicer 2.5.1 without warnings or supports (lid ≈ 47.0 g at 2 walls, 20 % infill).
- Layer-by-layer width check: no wall narrower than 0.85 mm (two lines at 0.42–0.45 mm).
  Thinnest walls: lid lip 1.0 mm, tray rim 0.9 mm; walls, top and bottom 2.0 mm.
  Narrower spots: the material between engraved letters (normal for engraved text) and the 0.58 mm webs
  between the four LED holes; those webs may print thin or break through, which is harmless:
  clear rods that touch don't leak light into each other.

## Files
| Path | Contents |
|---|---|
| `print/` | print-oriented STLs (use these) |
| `source/minimig-case.sc` | SolidCraft design with the full parametric history |
| `source/minimig-case.step`, `.3mf`, `-tray.stl`, `-lid.stl` | exports in the design's own orientation |
| `source/qmtech-minimig-pcb.step` | the board model the case was fitted to; the XC7A100T core board in it is modelled from the QMTECH user manual's dimension drawing (cooler height measured; its footprint and other part heights estimated) |
| `source/LiberationSans-Bold.ttf` | label font; if the label sketches in the `.sc` don't rebuild, point them at this file |
| `source/logo.svg` | the project logo as imported |
| `docs/exploded-view.png` | the picture above |
