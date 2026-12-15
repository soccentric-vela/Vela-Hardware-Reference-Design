# Vela rev-A I/O Voltage Domains

| Domain | Rail | Members |
|---|---|---|
| SoM PX-3 1.8 V | +1V8_IO | TLMM, QUP, CCI, MCLK, DMIC, MI2S, control pads; all SoM pull-ups |
| SoM P2 1.8/2.96 V | VREG_L6C/L9C | SDC2 and microSD VDD/VDDIO |
| Carrier 3.3 V | +3V3 | hub, TCA6416A, MCP2518FD, GNSS, EMC2301, J_EXP, camera 3.3 V |
| Service 3.3 V | +3V3_SVC | USB2422, FT4232H, translator B-sides |
| Translators | - | U_I2CLS0 (i2c-0), U_CAMI2C0-2, U_CAMGPIO0-2, U_LSGPIO1-2, U_LSEXP1-2 + U_I2CEXP, U_LSSVC1-2 |
| Isolated CAN | VISO_5V / GND_ISO_CAN | ISO1044 bus side, UCC12050 output, K_TERM |
| Isolated PoE primary | GND_POE / POE_VDD | TPS23730 primary, bridges, T_POE primary |
