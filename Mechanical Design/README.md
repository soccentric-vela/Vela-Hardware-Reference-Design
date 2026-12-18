# Vela — Mechanical Design

Vela rev-A: TurboX C6490 (QCS6490) AI video hub carrier and enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Vela enclosure, 3D view](images/Vela-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 176.0 x 136.0 x 48.6 mm |
| Parts | base-u, button-pushers, fan-cartridge, front-plate, lid, light-guides, mic-board, rear-plate |
| Model | Vela-Enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| base-u | 1 | 6063-T5 extrusion + CNC |
| lid | 1 | ADC12 die-cast / 6063 CNC prototype |
| front-plate | 1 | 2.0 mm 5052 laser + CNC |
| rear-plate | 1 | 2.0 mm 5052 laser + CNC |
| light-guides | 4 | Clear PC peg Ø3.0 |
| button-pushers | 3 | PC/ABS |
| mic-board | 1 | FR-4 76 x 8 x 1.0 mm, 4x SPH0641LU4H-1 |
| fan-cartridge | 1 | 1.5 mm Al shroud + 40x40x10 12 V fan (kit) |
| gap-pad-som | 1 | Bergquist TGP 6000 1.0 mm |
| gap-pad-nvme | 1 | Bergquist TGP 3000 1.5 mm |
| gap-pad-5g | 1 | Bergquist TGP 3000 1.5 mm |
| epdm-gasket | 3 | Conductive EPDM 1.0 mm die-cut + cord |
| sma-bulkhead | 4 | SMA-F bulkhead + U.FL pigtail |
| rpsma-bulkhead | 2 | RP-SMA-F bulkhead + U.FL pigtail |
| screw-board | 6 | M3 x 8 ISO 7380 A2 Torx T10 |
| screw-plate | 8 | M3 x 10 ISO 7380 A2 Torx T10 |
| screw-lid | 8 | M3 x 10 ISO 7380 A2 Torx T10 |
| screw-mic | 2 | M2 x 5 ISO 7380 A2 |
| rating-label | 2 | Brady B-423 / 3M 7871 UL 969 |

The full list is in [`Vela-mech-bom.csv`](Vela-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 01 | Envelope matches YAML/ME parameters | PASS |
| 02 | All manufactured parts present as solids | PASS |
| 03 | Real PCB STEP imported and aligned to YAML origin | PASS |
| 04 | PCB rests on 6 bosses with YAML clearances | PASS |
| 05 | Every edge connector window exists, centred, sized and webs >= 1.5 mm | PASS |
| 06 | All 6 antenna bulkhead openings exist in the extrusion side walls | PASS |
| 07 | Every YAML LED has a light-pipe hole and every mic has a lid port | PASS |
| 08 | Thermal pedestal stacks give 20-40 % pad compression | PASS |
| 09 | No solid interference between real PCB STEP and manufactured parts | PASS |
| 10 | PCB connectors align to windows; vertical drop-in verified | PASS |
| 11 | Screw engagements >= 1.5 x D and lid lugs clear of windows | PASS |

## Folder guide

| Path | Contents |
|---|---|
| `*.FCStd` | FreeCAD parametric enclosure model |
| `*.step` | Part and assembly STEP models |
| `*.stl` | Part STL meshes |
| `*mech-bom.csv` | Mechanical bill of materials |
| `drawings/` | 2D drawings of each part and the assembly (PDF) |
| `labels/` | Label and legend artwork (PDF/SVG) |
| `reference/` | The board's STEP model the enclosure was fitted against |
| `release/` | Enclosure release package for the build house |
| `fit-check.txt` | Board-to-enclosure fit check results and assumptions |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the electrical folder) |

## Drawings

- [`Vela-assembly-instructions.pdf`](drawings/Vela-assembly-instructions.pdf)
- [`base-u.pdf`](drawings/base-u.pdf)
- [`button-pushers.pdf`](drawings/button-pushers.pdf)
- [`fan-cartridge.pdf`](drawings/fan-cartridge.pdf)
- [`front-plate.pdf`](drawings/front-plate.pdf)
- [`lid.pdf`](drawings/lid.pdf)
- [`light-guides.pdf`](drawings/light-guides.pdf)
- [`mic-board.pdf`](drawings/mic-board.pdf)
- [`rear-plate.pdf`](drawings/rear-plate.pdf)

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open the `.FCStd` model in FreeCAD, or start from the STEP files in any CAD tool.
2. Change the enclosure to match your board: outline, openings and mounting positions.
3. Replace `reference/*.step` with your own board's STEP export from Electrical Design/3d/ and check the board against the enclosure for interference.
4. Keep `interface.yaml` identical in both folders; it is the contract between them.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
