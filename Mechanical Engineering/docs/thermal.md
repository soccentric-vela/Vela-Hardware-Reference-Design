# Vela rev-A Thermal Design

Inputs per EE §6.2 thermal column (sustained in-box W): SoM 11.4; NVMe 6.0; 5G 5.0; bridges (LT9611UXC+TC358743+DS90UB960) 3.2; PCIe switch 1.5; i226 1.2; misc 2.0; amplifier 0.5 -> 30.8 W loads + 6.9 W conversion losses = 37.7 W in-box at FULL fanless on DC.

Conductance estimate: lid base 0.176 x 0.136 = 0.0239 m2; 29 fins x 2 sides x 0.015 x 0.136 = 0.118 m2 x 0.7 efficiency = 0.083 m2; convection 6 x (0.0239+0.083) = 0.641 W/K; radiation 5 x 0.0782 (anodised epsilon 0.85) = 0.391 W/K; base/sides 0.20 W/K -> G_fanless = 1.23 W/K. Fan kit boosts fin convection x3 -> G_fan = 2.23 W/K.

| Case | In-box W | G (W/K) | Lid at 25 C | Lid at 40 C | Limit 60 C |
|---|---|---|---|---|---|
| DC full FULL fanless | 37.7 | 1.23 | 55.6 | 70.6 | met <= 25 C only |
| DC 22 W in-box cap fanless | 22.0 | 1.23 | 42.9 | 57.9 | met at 40 C |
| DC full load fan kit | 37.7 | 2.23 | 41.9 | 56.9 | met at 40 C |
| PoE fanless (PoC <= 2 ports) | 34.6 | 1.23 | 53.1 | 68.1 | cap applies > 25 C |

Rating string: "Enclosure -20..+25 C fanless at full FULL load; -20..+40 C fanless with the 22 W in-box cap; -20..+40 C at full load with the fan kit. SoM -25..+75 C (vendor)." Prototype test = EE T9: chamber 25 C fanless full load 2 h, 40 C with 22 W cap, 40 C with fan kit full load; log SoM thermal zones, throttle, NVMe/5G temperatures and lid thermocouple; lid <= 60 C and no throttling at each stated ambient.
