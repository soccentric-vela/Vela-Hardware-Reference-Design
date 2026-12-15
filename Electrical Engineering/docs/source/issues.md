# Vela rev-A Review Issues Log

| Issue | Topic | Resolution |
|---|---|---|
| ISS-001 | SoM VBATT vs VPH_PWR | VBATT is SoM input 3.8 V/3 A; VPH_PWR is module output test point |
| ISS-002 | PCIe controller count | One Gen3 x2 controller behind PI7C9X3G606 switch (DV-11) |
| ISS-003 | eDP availability | Removed (DV-1); DSI->HDMI only |
| ISS-004 | VSYS OVP/ILIM | LM5069 OVP 40.5 V, ILIM 6 A, 100 V FET |
| ISS-008 | JTAG pins | None on C6490 pad summary; debug via UART/EDL (DV-2) |
| ISS-011 | +1V2 core rail | Dedicated TPS62088 +1V2 for LT9611UXC/TC358743 |
| ISS-012 | SoM outline | Published 42.5 x 35.5 x 2.75 mm; pad map pending NDA drawing |
| ISS-013 | 5G peak current | +3V3_5G TPS56637 sized 4.5 A peak with 2x330 uF bulk |
| ISS-023 | PoE barrier | YAML barrier polygon + check_creepage + route guard |
| ISS-028 | GND bonding | H1-H6 plated GND to base; CAN domain clear of holes |
| ISS-031 | CCI buses | Four physical CCI pairs |
| ISS-035 | FPD bandwidth | 4x 1080p30; CSIPHY2 mux fallback |
| ISS-044 | Thread engagement | PEM SO-M3-5 through-thread 5.0 mm >= 1.5xD |
| ISS-053 | Mic port resonance | Lid mic board, pitch 20 mm, band <= 8 kHz |
| ISS-057 | pinout.yaml | Generated for all connectors and SoM pads |
