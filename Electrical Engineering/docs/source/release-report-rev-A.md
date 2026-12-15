# Vela rev-A Release Report

## 1. Summary
Vela rev-A is a 160 x 130 mm, 8-layer ENIG carrier for the Thundercomm TurboX C6490 (QCS6490) production SoM, with STD and FULL assembly variants and a 176.0 x 136.0 x 48.6 mm finned aluminium enclosure. Sources generate KiCad 10 schematic/PCB, manufacturing outputs, FreeCAD enclosure, verification reports and release packages.

## 2. Gate Summary
All gates in docs/gates.md and docs/enclosure/gates.md pass: ERC 0 errors, DRC 0 errors, 0 unconnected items, 0 schematic parity errors, all EE checks pass, 11/11 enclosure fit checks pass against the real build/3d/Vela.step with 0 NOT VERIFIED connectors.

## 3. Deviations
See docs/deviations.md (DV-1..DV-13) and docs/enclosure/deviations.md.

## 4. Open / Verified Items
The Thundercomm NDA pad map, exact SoM height and vendor drawings remain flagged for prototype confirmation; see docs/som.md and docs/datasheets.md. All generated design values are recorded in docs/value-provenance.md.

## 5. Known Risks / Prototype Proof
First article must prove SoM LGA reflow, VBATT transient at 3 A, PI7C9X3G606 PCIe enumeration, PoE isolation/thermal, FPD PoC current limits, enclosure thermal performance and antenna VSWR.

## 6. Contract Changes
See docs/contract-change-proposal.md.

## 7. Package Files
`make release` prints SHA-256 digests for build/release/Vela-rev-A-mfg.zip and build/release/Vela-rev-A-enclosure.zip.
433cb4e484a042427692d8e32650171bd240a574ca50f29eb30f72f6c5d6aa64  build/release/Vela-rev-A-mfg.zip
493c61e3296a09d929c9e95ad68e023c70fee5eb6b665cebc3268d648187c73e  build/release/Vela-rev-A-enclosure.zip
