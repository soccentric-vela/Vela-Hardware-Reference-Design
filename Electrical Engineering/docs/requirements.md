# Vela rev-A Requirements

| ID | Domain | Requirement | Limit / target | Source | Verification |
|---|---|---|---|---|---|
| R-001 | Product | TurboX C6490 (QCS6490) production SoM carrier | 160 x 130 mm, 8 layers | soccentric-vela.md | check_placement |
| R-002 | Variants | STD and FULL assembly variants; FULL adds 5G, HDMI-in, FPD PoC, USB-PD, GNSS, SIM, fan | BOM split | EE §1.2 | check_bom |
| R-003 | Power | DC 9-36 V input, 6 A ILIM, OVP 40.5 V, reverse protection | 89.4 W max VSYS | EE §6.2 | check_power |
| R-004 | Power | PoE IEEE 802.3bt Type 3 Class 6 PD -> 12 V | 51 W PD input | EE §6.1 | check_creepage |
| R-005 | Power | USB-PD 20 V/3 A sink (FULL) | TPS25750 | EE §6.1 | check_sequence |
| R-006 | Rails | VSYS -> +12V 8 A; +12V -> VBATT 3.8 V, +3V3, +3V3_NVME, +3V3_5G, +5V | +/-2 % setpoint | EE §6.1 | check_power |
| R-007 | SoM | VBATT 3.0 A max, Kelvin sense; VPH_PWR unloaded test point | 3.6-4.8 V | EE §6.1 | check_som_pads |
| R-008 | Boot | EDL via J_SVC + SW_EDL / FT ch D; UFS boot; microSD data | SW_EDL path | EE §7.3 | check_sequence |
| R-009 | Debug | FT4232H ch A debug UART ttyMSM0; ch B ttyHS1; no SoM pad driven unpowered | +1V8_IO pull-ups | EE §6.3 | check_backpower |
| R-010 | Storage | M.2 M-key NVMe on PCIe Gen3 x2 through PI7C9X3G606 | 2.5 A on +3V3_NVME | EE §7.6 | check_hs |
| R-011 | Network | i226-IT 2.5GbE on PCIe x1 + 802.3bt magjack | 2.5 Gb/s | EE §7.6 | check_hs |
| R-012 | USB | USB5744 4-port hub: 2x USB-A, USB-C data, M.2 B-key 5G | 1.5 A USB-C, 1 A USB-A | EE §7.4 | check_bom |
| R-013 | Display | DSI0 -> LT9611UXC -> HDMI out 4K30 | 4-lane DSI | EE §5.1 | check_hs |
| R-014 | HDMI in | TC358743 HDMI-A -> CSI-2 (FULL) | 1080p60 | EE §5.1 | check_bom |
| R-015 | Cameras | 3x 22-pin CSI FPC + CSIPHY2 2:1 mux | 3.3 V camera modules | EE §9.1 | check_placement |
| R-016 | FPD | DS90UB960 quad FPD-Link III, PoC 0.3 A/port | 4x 1080p30 | EE §5.1 | check_bom |
| R-017 | CAN | MCP2518FD + ISO1044 isolated CAN-FD, switched 120 ohm | 2 Mbit/s, 2 mm barrier | EE §7 | check_creepage |
| R-018 | GNSS | MAX-M10S UART + PPS + antenna bias (FULL) | 3.3 V active antenna | EE §5.1 | check_bom |
| R-019 | Audio | 4 PDM mic FPC + MAX98360A 3.2 W class-D | <=8 kHz array band | EE §5.3 | check_bom |
| R-020 | Sensors | ISM330DHCX IMU, SLB9672 TPM 2.0, TMP1075 x2, EEPROM | I2C/SPI maps | EE §7.3 | check_i2c |
| R-021 | Expansion | 2x20 J_EXP internal header, 3.3 V translated | 0.5 A 3.3 V switch | EE §9 | check_placement |
| R-022 | Mechanical | 6x plated GND M3 holes H1-H6, board frame shared with YAML | +/-0.10 mm placement | interface.yaml | check_placement |
| R-023 | Isolation | PoE 1500 V primary barrier 2.0 mm; CAN 2.0 mm creepage | all layers | EE §3 | check_creepage |
| R-024 | Manufacturing | 8-layer 1.6 mm ENIG matte-black stackup, 0 DRC/ERC errors | IPC-6012 class 2 | EE §11 | check_reports |
