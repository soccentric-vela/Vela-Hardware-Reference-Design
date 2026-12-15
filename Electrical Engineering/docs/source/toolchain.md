# Vela rev-A Toolchain

- Docker-only reproducible build, pinned `kicad/kicad:10.0.8-full` digest and FreeCAD 26.3.0 AppImage SHA-256.
- `kicad-cli` 10.0.8, KiCad Python `pcbnew` 10.0.8, FreeCAD 26.3.0, GNU Make, Python 3 with numpy/pyyaml/pillow.
- Freerouting v2.1.0 jar included; deterministic in-repo A* router used for rev-A DRC-clean routing.
- `make setup` prints: KiCad 10.0.8, pcbnew 10.0.8, FreeCAD 26.3.0.
- Host needs only Docker and GNU Make; local GUI KiCad/FreeCAD installs are never used.
