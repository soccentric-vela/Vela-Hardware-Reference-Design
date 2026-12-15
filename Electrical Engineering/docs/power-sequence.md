# Vela rev-A Power Sequence

1. VSYS valid (OR-ing DC / PoE 12 V / USB-PD; LM5069 OVP 40.5 V, ILIM 6 A) -> LM5177 +12V.
2. +12V enables TPS56637 rails: VBATT 3.8 V, +3V3, +3V3_NVME, +3V3_5G (FULL); LM61495 +5V.
3. VBATT present: CBL_PWR_N strapped low (R_CBL 0R) for auto power-on; SW_PWR also asserts PHONE_ON_N.
4. SoM PMIC sequences internal rails; +1V8_IO appears; U_1V8 enabled by GPIO_1V8_EN.
5. +1V8 enables U_1V2, U_1V1 and U_PSWC; PCIe switch held reset by PCIE1_RESET_N until SoC release.
6. Back-power rule: all SoM 1.8 V signals pulled to +1V8_IO or isolated via Ioff translators/open-drain FETs.
7. Optional loads (PoC, USB VBUS, 5G, CSI power, J_EXP power, fan) default off via TCA6416A pull-downs and are enabled by software per source class.
