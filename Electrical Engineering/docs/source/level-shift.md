# Vela rev-A Level Shifting

| Translator | Direction / domain | Signals |
|---|---|---|
| U_I2CLS0 (TCA9406) | 1.8 V QUP I2C0 -> 3.3 V i2c-0 | SCL/SDA |
| U_I2CEXP (LSF0102) | 1.8 V QUP I2C2 -> 3.3 V J_EXP | SCL/SDA |
| U_LSSVC1/2 (SN74AXC4T774) | 1.8 V SoM UART <-> 3.3 V FT4232H | DBG UART, AUX UART |
| U_LSGPIO1/2 (SN74AXC8T245) | 1.8 V TLMM <-> 3.3 V | CAN/GNSS/IMU/TPM/PD/SRC/PSW control |
| U_LSEXP1/2 (SN74AXC8T245) | 1.8 V QUP SPI/UART/GPIO <-> 3.3 V J_EXP | J_EXP signals |
| U_CAMI2C0-2 (TCA9406) | 1.8 V CCI <-> 3.3 V camera | CCI SCL/SDA |
| U_CAMGPIO0-2 (SN74AXC4T774) | 1.8 V TLMM <-> 3.3 V | CAM GPIO0/1 |
