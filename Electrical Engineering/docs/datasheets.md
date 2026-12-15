# Vela rev-A Datasheets and Verified Parts

| Part | MPN | Manufacturer | Key verified parameters |
|---|---|---|---|
| SoM | TurboX C6490 industrial SKU | Thundercomm | QCS6490, 8 GB + 128 GB uMCP, LGA, -25..+75 C (NDA pad map pending) |
| DC input fuse | 0451008.MRL | Littelfuse | 8 A fast, > 6 A ILIM |
| DC TVS | SMBJ36A | Littelfuse | VR 36 V, VBR 40.0-44.2 V, VC 58.1 V |
| OR controller | LM74700QDBVRQ1 | TI | 65 V ideal diode, reverse blocking |
| Hot-swap | LM5069MM-2/NOPB | TI | OVP 40.5 V, UVLO 8.5 V, ILIM 6 A |
| Buck-boost | LM5177RHFR | TI | 4-switch, +12 V 8 A |
| 6 A buck | TPS56637RPAR | TI | VREF 0.6 V, 6 A sync buck |
| 5 V buck | LM61495RPHR | TI | VREF 1.0 V, 5 V rail |
| 1.8 V buck | TPS62827DMQR | TI | 2 A MicroSiP, VREF 0.6 V |
| 1.2/1.1/1.0 V buck | TPS62088YFPR | TI | 3 A, VREF 0.6 V |
| PoE PD | TPS23730RMTR | TI | 802.3bt Type 3 Class 6 + forward |
| USB-PD sink | TPS25750DRJKR | TI | 20 V/3 A and 15 V/3 A contracts |
| PCIe switch | PI7C9X3G606GP | Diodes | Gen3 x2 upstream -> x2 NVMe + x1 NIC |
| 2.5GbE | i226-IT | Intel | PCIe x1, 2.5GBASE-T |
| USB hub | USB5744/2G | Microchip | 4-port USB 3.2 Gen1 |
| Service hub | USB2422T/MJ | Microchip | 2-port USB 2.0 |
| FT bridge | FT4232HQ-REEL | FTDI | quad UART/MPSSE |
| HDMI out | LT9611UXC | Lontium | DSI 4-lane to HDMI |
| HDMI in | TC358743XBG | Toshiba | HDMI to CSI-2 |
| FPD deserializer | DS90UB960WRTDRQ1 | TI | quad FPD-Link III |
| PoC protector | MAX20087ATPA/V+ | ADI | 4x 0.3 A current limit |
| CAN-FD | MCP2518FDT-E/QBB | Microchip | SPI CAN-FD controller |
| CAN iso xcvr | ISO1044BDWVR | TI | isolated CAN-FD, 5 kV |
| CAN iso power | UCC12050DVER | TI | isolated 5 V 0.1 A |
| GNSS | MAX-M10S-00B | u-blox | UART + PPS |
| IMU | ISM330DHCXTR | ST | 6-axis SPI |
| TPM | SLB9672VU20FW1611XTMA1 | Infineon | SPI TPM 2.0 |
| Amp | MAX98360AENL+ | ADI | I2S 3.2 W class-D |
