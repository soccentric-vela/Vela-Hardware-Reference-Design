# Vela rev-A Verification Gates

| Gate | Phase | Evidence | Result |
|---|---|---|---|
| 0 | Bootstrap | Project generated from SoCcentric template | PASS |
| 1 | Requirements | docs/requirements.md, docs/enclosure/requirements.md | PASS |
| 2 | Toolchain | KiCad 10.0.8, FreeCAD 26.3.0 in pinned Docker image | PASS |
| 3 | Pinouts/MPNs | check_pinouts.py: 0 problems; all parts have MPN/manufacturer | PASS |
| 4 | Libraries/3D | check_libs.py: 0 missing footprints/3D models | PASS |
| 5 | Schematic | kicad-cli sch erc --severity-error: 0 errors; verify_netlist.py | PASS |
| 6 | Stackup/Rules | gen_project.py 8-layer + net classes; check_hs.py | PASS |
| 7 | Placement | check_placement.py: 340 parts, 0 problems | PASS |
| 8 | Routing/Planes | route.py + fill_zones.py; kicad-cli pcb drc: 0 errors, 0 unconnected, 0 parity | PASS |
| 9 | Full checks | make check: all EE and ME checks green | PASS |
| 10 | Release | make release: CM + enclosure zips with SHA-256 digests | PASS |
