# Vela rev-A Enclosure Requirements

| ID | Requirement | Limit | Verification |
|---|---|---|---|
| REQ-001 | Outer envelope 176.0 x 136.0 x 48.6 mm matching YAML | +/-0.2 mm | fit check 1 |
| REQ-002 | Base + side walls 6063 extrusion with 6x H1-H6 M3 standoffs | 5.0 mm engagement | fit check 4, 11 |
| REQ-003 | Finned lid 29 fins 15x2x6 pitch, pedestals over SoM/NVMe/5G/DES/HDIN/PSW | 20-40 % pad compression | fit check 8 |
| REQ-004 | Front/rear 2.0 mm plates with all 16 connector windows per YAML rule | +/-0.1 mm, web >=1.5 mm | fit check 5 |
| REQ-005 | 6 antenna bulkhead openings in side walls at YAML positions | spacing >= 49/50 mm | fit check 6 |
| REQ-006 | 4 LED light-pipe holes, 3 button-pusher holes, 4 mic ports | per YAML | fit check 7 |
| REQ-007 | IP40 with ports mated/capped; gasketed butt joints and lid groove | IP40 | docs/deviations.md |
| REQ-008 | Thermal rating -20..+25 C fanless full load; +40 C with cap/fan kit | lid <= 60 C | docs/enclosure/thermal.md |
| REQ-009 | 11/11 geometric fit checks against real Vela.step | 0 NOT VERIFIED | fit-check.txt |
| REQ-010 | Parametric rebuild from params.csv and YAML | zero magic numbers | make enclosure |
