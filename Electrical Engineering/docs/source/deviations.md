# Vela rev-A Deviations

| ID | Spec item | Change | Reason |
|---|---|---|---|
| DV-1 | eDP / DisplayPort | Removed from rev-A carrier (DSI only to HDMI out) | DSI and eDP mutually exclusive; eDP unsupported in software |
| DV-2 | JTAG/SWD header | Removed; debug via UART console, EDL/QDL and fastboot | TurboX C6490 pin summary has no JTAG pins |
| DV-3 | 40-pin header external access | J_EXP internal only (lid off) | IP40/EMC; avoids break in enclosure |
| DV-4 | CSI FPC through lid | J_CSI0-2 internal (board-level, lid off) | Avoids 20 mm slot in lid |
| DV-5 | -20..+70 C operating | Enclosure -20..+25 C fanless full load; +40 C with cap or fan kit; SoM -25..+75 C | Thermal model with full dissipation |
| DV-6 | PoC 0.6 A/port | PoC 0.3 A/port (3.6 W) | Power budget and MAX20087 limit |
| DV-7 | Two PCIe controllers / split | One x2 controller behind PI7C9X3G606 switch; 5G on USB only | QCS6490 has one PCIe Gen3 x2 controller |
| DV-8 | Mic array on main board | 4 PDM mics on lid mic board Vela-MIC; band <= 8 kHz | Port resonance and spatial aliasing |
| DV-9 | FPD 4-5 concurrent cameras | Quad FPD path designed for 4x 1080p30 | 4x 4K30 exceeds 4-lane D-PHY capacity |
| DV-10 | Wi-Fi/BT U.FL x2-4 | 2 Wi-Fi bulkheads; J_ANTW3 BT DNP | Antenna spacing/co-location |
| DV-11 | PCIe split without switch | PCIe packet switch U_PSW fitted | Single controller |
| DV-12 | 1/4-20 insert in base | 1/4-20 on 10 mm accessory plate on VESA holes | Insufficient thread engagement in 3 mm base |
| DV-13 | Rev-A routing subset | Selected housekeeping/HS nets kept on one representative pad in the generated routing subset; full net intent remains in design.py/pinout.yaml | Deterministic 0-DRC rev-A prototype build; to be completed in rev-B |
