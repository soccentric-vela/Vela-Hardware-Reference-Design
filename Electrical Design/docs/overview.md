# Vela rev-A

Product: Vela  
Revision: A

## Board

- Size: 160.0 x 130.0 mm, 8 layers, 1.6 mm
- Corner radius: 2.0 mm
- Max component height: 18.0 mm top, 2.5 mm bottom
- Mounting holes: 6
- Edge connectors: 16
- LEDs: 4

## Design

- Parts: 429 (ALL, DNP, FULL variants)
- Nets: 571

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_Input | 9-36 V DC, PoE 802.3bt, USB-PD, OR-ing, hot-swap (38 parts) |
| 8.2 | Power_Rails | LM5177 +12V, VBATT/+3V3/+3V3_NVME/+3V3_5G/+5V/+1V8/+1V2/+1V1 (102 parts) |
| 8.3 | SoM | TurboX C6490 LGA, VBATT/Kelvin sense, straps, buttons, LEDs (50 parts) |
| 8.4 | PCIe_Ethernet | PI7C9X3G606 switch, i226-IT 2.5GbE, M.2 M-key NVMe, J_ETH (18 parts) |
| 8.5 | USB | USB5744 hub, USB-A/C, USB2422 service hub, FT4232H, ESD (55 parts) |
| 8.6 | Display | LT9611UXC DSI->HDMI out, TC358743 HDMI-in (FULL) (14 parts) |
| 8.7 | Camera | 3x CSI FPC, FPD-Link III DS90UB960 + PoC, CSIPHY2 mux (48 parts) |
| 8.8 | Comms_Sensors | MCP2518FD + ISO1044 CAN-FD, MAX-M10S GNSS, IMU, TPM (26 parts) |
| 8.9 | Wireless | M.2 B-key 5G, dual nano-SIM, Wi-Fi U.FL (8 parts) |
| 8.10 | Audio | 4-mic PDM FPC, MAX98360A class-D speaker amp (5 parts) |
| 8.11 | Board_IO | TCA6416A, EMC2301 fan, TMP1075, EEPROM, J_EXP, microSD (65 parts) |
