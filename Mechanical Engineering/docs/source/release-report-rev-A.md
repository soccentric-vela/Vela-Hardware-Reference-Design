# Vela rev-A Enclosure Release Report

## 1. Summary
BaseU 6063-T5 extrusion, finned Lid (ADC12 die-cast / 6063 CNC prototype), 2.0 mm 5052 FrontPlate and RearPlate, 4 light-guide pegs, 3 button pushers, MicBoard and optional FanCartridge. Overall envelope 176.0 x 136.0 x 48.6 mm.

## 2. Gates
All phases in docs/enclosure/gates.md PASS.

## 3. Fit Check
11/11 geometric fit checks pass against the real KiCad-exported `build/3d/Vela.step` (SHA-256 printed in build/enclosure/fit-check.txt); boolean common volume with manufactured solids = 0.000000 mm3; 0 NOT VERIFIED connectors; 16/16 edge connectors aligned.

## 4. Deviations
See docs/enclosure/deviations.md and docs/enclosure/yaml-change-request.md (none in rev-A).

## 5. Thermal
See docs/enclosure/thermal.md: G=1.23 W/K fanless, 2.23 W/K with fan kit; 37.7 W in-box full load; rating -20..+25 C fanless full load, +40 C with 22 W cap or fan kit; prototype T9 must prove lid <= 60 C and no throttling.

## 6. Package
`make release` builds build/release/Vela-rev-A-enclosure.zip with STEP, STL, drawings, BOM, labels, source FCStd and README-build-house.md, printing SHA-256 digests.

## 7. Package Digests
SHA-256 digests are printed by `make release` and archived in `build/release/`; final rev-A digests:
- `Vela-rev-A-mfg.zip`: 433cb4e484a042427692d8e32650171bd240a574ca50f29eb30f72f6c5d6aa64
- `Vela-rev-A-enclosure.zip`: 493c61e3296a09d929c9e95ad68e023c70fee5eb6b665cebc3268d648187c73e
