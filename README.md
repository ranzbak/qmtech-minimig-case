# Open AARS case (qmtech-minimig board)

3D-printable two-part case for the Open AARS (Adaptive Amiga Retro System) board.
Outside size 112.6 × 104.6 × 31.6 mm.

## print/ — ready to slice
| File | Orientation | Notes |
|---|---|---|
| `openaars-case-tray.stl` | bottom on the bed | no supports |
| `openaars-case-lid.stl`  | already flipped: lid top on the bed | no supports |

Print the parts one after the other, closed side down, walls up.

Checks done on these files:
- closed, manifold meshes (no open edges, flipped or zero-area triangles); volumes match the CAD within 0.02 %;
- slice in OrcaSlicer 2.5.1 without warnings or supports (0.4 mm nozzle, 0.2 mm layers; tray ≈ 32 g, lid ≈ 39 g);
- layer-by-layer width check: no wall narrower than 0.85 mm (2 lines at 0.42–0.45 mm, Prusa / Elegoo defaults).
  Thinnest walls: lid lip 1.0 mm, tray alignment rim 0.9 mm, case walls and top 2.0 mm.
  Only the material between engraved letters is narrower, which is normal for engraved text.

Suggested: PETG or PLA, 0.2 mm layers, 3 walls, 15–20 % infill, elephant-foot compensation on
(engraved logo and labels on the bed side are 0.6 mm lines).

## Features
- Vent grille on the lid top: 13 through-slots over the FPGA, continued by 4 blind grooves; side vents left and right.
- 3 mm free space above the FPGA cooling block.
- Two flex-tab buttons in the lid: "Reset" (SW2) and "OSD" (SW1).
- Opening above the 1×4 programming header for a debug cable.
- Labels: "DF0:" (SD card), "Port 2" / "Port 1" (DE-9), "Keyboard" / "Mouse" (PS/2), "Open AARS" and the logo on top,
  "Open AARS" on the bottom. Inside the lid: a Guru Meditation box and the maker's name.
- Lip on the tray that aligns the lid; 4 pockets for rubber feet.

## Hardware
- 4 × M3 × 16 button head (ISO 7380) or socket head, inserted from below, self-tapping into Ø2.6 mm pilot holes
  (drill out for M3 heat-set inserts if the case will be opened often).
- Optional: M3 self-tapping screws for the 4 standoffs under the core board.
- 4 × rubber feet up to Ø12.7 mm (pockets Ø13 × 0.5 mm).

## Assembly
1. Optional: screw the board to the 4 inner standoffs.
2. Plug in the core board.
3. Put the lid on (the lip on the tray aligns it).
4. Fit the 4 screws from below, then the feet.

## source/
- `minimig-case.sc` — SolidCraft design (parametric timeline); `minimig-case.step`, `minimig-case.3mf`,
  and STLs in the design's own orientation.
- `qmtech-minimig-pcb.step` — the board model the case was fitted to.
- `LiberationSans-Bold.ttf` — font of the labels. The `.sc` refers to a temporary copy of it;
  if the label sketches don't rebuild, point them at this file.
- `logo.svg` — the goatse_01 logo as imported.
