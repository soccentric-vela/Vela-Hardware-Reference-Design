# Vela rev-A Programming and Debug

- Service port J_SVC: USB-C 2.0 routed through USB2422 to FT4232H and SoC USB0 HS (TS3USB221A/TS3USB221A mux).
- FT4232H channel A: debug UART `ttyMSM0` (pads AB20/AC20) via SN74AXC4T774.
- Channel B: aux UART `ttyHS1`; channels C/D: spare / open-drain FET control of PON, RESIN, EDL, SVC_SEL.
- SoM EDL: SW_EDL asserts EDL_REQ# -> U_BTN inverter -> FORCED_USB_BOOT; QDL/QFIL flashes UFS over J_SVC.
- Fastboot/adb available in normal boot; SW_EDL while running switches USB0 HS to service mode and holds USB5744 in reset.
- No JTAG/SWD on C6490 (DV-2); test points for all rails, console TX/RX, boot straps and control signals are provided.
