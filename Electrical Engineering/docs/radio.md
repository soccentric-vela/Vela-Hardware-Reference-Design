# Vela rev-A Radio and Antenna Notes

- Wi-Fi 6E/BT 5.2: WCN6856 on the TurboX C6490 SoM; module FCC grant 2AOHHTURBOX-C6490. Side-wall RP-SMA bulkheads ANT_W0 (left, Y=67.5) and ANT_W1 (right, Y=67.5) at Z=15.6; antenna gain <= 2.5 dBi (2.4 GHz) / 2.6 dBi (5-6 GHz). Third BT antenna J_ANTW3 is DNP (DV-10).
- 5G Sub-6: reference module Quectel RM520N-GL on M.2 B-key; four SMA bulkheads ANT_5G1-4 at Y=15/120 on left/right walls; spacing >= 49 mm same system / >= 50 mm other system; feed cables 1.37 mm coax 120/220 mm.
- GNSS: MAX-M10S active antenna on front-edge SMA J_GNSS (FULL); bias limited by MAX4995; RF ESD <= 0.5 pF.
- Co-location: KDB 996369 D03 analysis required for Wi-Fi + 5G + GNSS; 6 GHz band is not used for UAS control or communication per grant condition.
- Antenna VSWR and cable loss (<= 2 dB budget) verified on first prototype.
