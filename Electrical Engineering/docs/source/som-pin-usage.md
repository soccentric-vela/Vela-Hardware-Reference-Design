# Vela rev-A SoM Pad Usage

Generated accounting of the TurboX C6490 LGA pads is written to `build/kicad/pinout.yaml` (`som_pins`) by `hardware/generate/gen_pinout.py` and checked by `hardware/check/check_som_pads.py`. The table records 227 carrier-relevant pad entries with pad name, signal name, kind and assigned net (used / strap / NC with reason).

Key groups:
- VBATT A5-A8/B5-B8 -> VBATT 3.8 V; VPH_PWR C1-C3/D1-D3 -> output test point.
- PHONE_ON_N M8, PM_RESIN_N L8, FORCED_USB_BOOT M7, CBL_PWR_N H4, FAULT_N AC21.
- PCIe Gen3 x2 PCIE1_* -> U_PSW; USB0 SS + HS -> USB5744 / TS3USB221A; DSI0 -> LT9611UXC; CSI0-4 -> cameras/bridges.
- SDC2 -> J_SD with VREG_L9C_2P96/VREG_L6C_2P96; CCI0-3 -> cameras/bridges; DMIC0/1 and MI2S -> J_MIC/U_AMP.
- Debug UART AB20/AC20 -> FT4232H ch A; QUP UART/I2C/SPI and TLMM GPIOs mapped in design.py and docs/io-levels.md.
- RF pads A25 (CH0), D28 (CH1), A22 (BT DNP) -> J_ANTW1-3.

The Thundercomm NDA pad map remains flagged warning for prototype confirmation; every pad entry is accounted for with used/strap/NC status.
