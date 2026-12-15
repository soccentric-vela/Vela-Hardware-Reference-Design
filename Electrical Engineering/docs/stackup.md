# Vela rev-A Stackup and Impedance

| Layer | Use | Copper | Dielectric below | Thickness (mm) | Er |
|---|---|---|---|---|---|
| L1 | sig/comp | 0.5 oz + plating (45 um) | prepreg | 0.10 | 3.8 |
| L2 | GND plane | 1 oz (35 um) | core | 0.15 | 3.9 |
| L3 | sig (MIPI/PCIe/USB) | 0.5 oz (18 um) | prepreg | 0.20 | 3.8 |
| L4 | +3V3 plane | 1 oz | core | 0.36 | 3.9 |
| L5 | sig/power | 1 oz | prepreg | 0.20 | 3.8 |
| L6 | +5V plane | 1 oz | core | 0.15 | 3.9 |
| L7 | sig/power | 0.5 oz | prepreg | 0.10 | 3.8 |
| L8 | GND plane/sig | 0.5 oz + plating | - | - | - |

Nominal 1.6 mm +/-0.10 mm, Isola 370HR or equal Tg >= 170 C, ENIG, matte black mask, white silk. Controlled impedance: PCIe 85 ohm diff, USB 3 90 ohm, USB 2 90 ohm, MIPI D-PHY 100 ohm, HDMI 100 ohm, Ethernet 100 ohm, FPD/RF 50 ohm SE/GCPW. Widths computed by CM impedance solver; coupon report is the fab gate.
