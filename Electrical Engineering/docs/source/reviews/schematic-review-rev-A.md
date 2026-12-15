# Vela rev-A Schematic Review

Reviewer: LLM agent; date: 2026-12-10; revision rev-A.

- All 11 hierarchical sheets generated from hardware/design.py with centered root index and project-local symbol/footprint libraries.
- ERC: 0 errors (`kicad-cli sch erc --severity-error`).
- Netlist verification: 0 mismatches between design.py intent and exported schematic netlist.
- Pinout cross-check: 0 problems; every wired pad matches independent pinouts.py and no NC pin is wired.
- Power: feedback dividers verified within 2 % of target; all rails have test points and bulk capacitors.
- Isolation: PoE 1500 V barrier polygon and CAN 2.0 mm domain checked by check_creepage.py.
- Open items: Thundercomm NDA pad map and exact module drawing pending for prototype confirmation.
