# Vela-Hardware-Reference-Design

TurboX C6490 (Qualcomm QCS6490) AI video hub: carrier board and enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Vela board](Electrical%20Design/images/Vela-pcb.png)

## Features

- TurboX C6490 module; 9-36 V DC or 802.3bt PoE input
- 2.5 Gigabit Ethernet (i226-IT), USB hub, M.2 M-key NVMe behind a PCIe switch
- HDMI output, 3x CSI camera connectors
- Isolated CAN FD, motion sensor, TPM
- Microphone array, speaker amplifier, fan control
- Two build variants: `STD`, and `FULL`, which adds USB-PD input, HDMI input, quad FPD-Link III cameras (DS90UB960), GNSS, M.2 5G with dual SIM

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **Clean tool reports only.** ERC and DRC report no violations and no unconnected items. That does not show that a built board works.
- **The release packages are not ready to send.** Their own README files still have placeholders for quantity and contact, and refer to test and bring-up documents that are not in this repository.
- **Open values.** 70 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

## Design data

| Item | Value |
|---|---|
| Board | 8-layer, 160 x 130 mm, 1.6 mm thick |
| Schematic | 11 sheets, 429 parts, 571 nets |
| BOM `STD`, lines / placed parts | 219 / 377 |
| BOM `FULL`, lines / placed parts | 252 / 426 |
| ERC | 0 violations |
| DRC | 0 violations, 0 unconnected items |
| Enclosure | 176 x 136 x 48.6 mm |
| Fit check | 11 of 11 checks pass |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-vela/Vela-Hardware-Reference-Design.git
cd Vela-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Vela.kicad_pro`](Electrical%20Design/kicad/Vela.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Vela-Enclosure.FCStd`](Mechanical%20Design/Vela-Enclosure.FCStd) in FreeCAD |
| Board and enclosure together | [`Vela-assembly.step`](Mechanical%20Design/Vela-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Vela.ipc2581.xml`, `fab/Vela-odb.zip` |
| Electrical test netlist | `fab/Vela.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Vela-rev-A-bom-STD.csv`, `bom/Vela-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Vela.step`, `3d/Vela-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |
| Design source data | `docs/source/pd-config.json` |
| Manufacturing package | `release/Vela-rev-A-mfg.zip` |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Vela-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`. `release/Vela-rev-A-enclosure.zip` is the enclosure package, with the Python model sources.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository. The enclosure package holds the mechanical model sources only.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Electrical Design/programming/` | Programming pointer |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Vela-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

No software in the other repositories builds or includes these files, so it stands alone in the diagram. The test and validation repository has EE and ME test lists for it.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [README.md](Electrical%20Design/programming/README.md): a short pointer; the documents it names are not in this repository
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
