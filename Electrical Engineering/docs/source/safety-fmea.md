# Vela rev-A Safety FMEA

| Failure | Effect | Mitigation |
|---|---|---|
| DC input overvoltage | Rail damage/fire | SMBJ36A TVS, LM74700 65 V, LM5069 OVP 40.5 V, 8 A fuse |
| Reverse polarity | Damage | LM74700 ideal diode controllers |
| PoE overvoltage/overcurrent | Isolation breakdown | TPS23730 Class 6, SMAJ58A, 1500 V transformer, Y-cap 2 kV |
| USB port short | Rail droop | TPS2553 current-limited switches 1.0/1.0/1.5 A |
| PoC camera short | Port damage | MAX20087 0.3 A/port current limit |
| Thermal overload | Throttle/touch hazard | Aluminum enclosure, pedestals, TMP1075, 22 W cap/fan kit, 60 C touch limit |
| CAN bus fault | Transceiver damage | ISO1044 isolation, CAN ESD, 120 ohm termination |
| Firmware corruption | Denial of service | UFS A/B, TPM 2.0, secure boot |
