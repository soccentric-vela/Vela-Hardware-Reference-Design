# Vela — Electrical Design

Vela rev-A: TurboX C6490 (QCS6490) AI video hub carrier and enclosure. This folder holds the electrical design: the KiCad project for the 8-layer 160 × 130 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Vela PCB, 3D view](images/Vela-pcb.png)

## Board

- Size: 160 × 130 mm, 8 layers, 1.6 mm thick
- Corner radius: 2.0 mm
- Max component height: 18.0 mm top, 2.5 mm bottom
- Mounting holes: 6

The design has 429 parts and 571 nets across 11 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_Input | 9-36 V DC, PoE 802.3bt, USB-PD, OR-ing, hot-swap (38 parts) |
| 8.2 | Power_Rails | LM5177 +12V, VBATT/+3V3/+3V3_NVME/+3V3_5G/+5V/+1V8/+1V2/+1V1 (102 parts) |
| 8.3 | SoM | TurboX C6490 LGA, VBATT/Kelvin sense, straps, buttons, LEDs (50 parts) |
| 8.4 | PCIe_Ethernet | PI7C9X3G606 switch, i226-IT 2.5GbE, M.2 M-key NVMe, J_ETH (18 parts) |
| 8.5 | USB | USB5744 hub, USB-A/C, USB2422 service hub, FT4232H, ESD (55 parts) |
| 8.6 | Display | LT9611UXC DSI->HDMI out, TC358743 HDMI-in (FULL) (14 parts) |
| 8.7 | Camera | 3x CSI FPC, FPD-Link III DS90UB960 + PoC, CSIPHY2 mux (48 parts) |
| 8.8 | Comms_Sensors | MCP2518FD + ISO1044 CAN-FD, MAX-M10S GNSS, IMU, TPM (26 parts) |
| 8.9 | Wireless | M.2 B-key 5G, dual nano-SIM, Wi-Fi U.FL (8 parts) |
| 8.10 | Audio | 4-mic PDM FPC, MAX98360A class-D speaker amp (5 parts) |
| 8.11 | Board_IO | TCA6416A, EMC2301 fan, TMP1075, EEPROM, J_EXP, microSD (65 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 219 | 377 | 33 |
| FULL | 252 | 426 | 37 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 0 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `programming/` | Programming and boot configuration |
| `release/` | Manufacturing release package |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Vela.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
