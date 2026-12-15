# Vela rev-A Test Specification

| Test | Method | Limit |
|---|---|---|
| T1 | DC 9/12/18/24/36 V, 39.6 V 100 ms, reverse -36 V, OVP ramp 36->41 V; source OR-ing DC/PoE/PD | No part over rating; VSYS disconnects at 40.5 V +/- tol |
| T2 | EDL flash over J_SVC; UFS boot; FT ch A console; fastboot; SW_EDL path | Pass |
| T3 | 2.5GbE iperf, PoE class read, WoL | >= 2.3 Gb/s |
| T4 | NVMe fio read through switch; each USB port; 5G + USB SSD | >= 1.5 GB/s NVMe, >= 400 MB/s USB |
| T5 | HDMI out 4K30 and 1080p60 | Pass |
| T6 | 3x CSI capture; 4x FPD 1080p30 with PoC readback; CSI mux fallback; HDMI-in 1080p60 | Pass |
| T7 | 5G attach both SIMs; Wi-Fi 6E + BT; GNSS fix + PPS | Pass |
| T8 | CAN-FD 2 Mbit/s loopback + 120 ohm switch; IMU/TPM/mic array/speaker | Pass |
| T9 | Thermal: 25 C fanless full load 2 h; 40 C fanless 22 W cap; 40 C fan kit full load | Lid <= 60 C, no throttle |
| T10 | Power-source policy per class; no brown-out | Pass |
| T11 | Back-power: SoM off, J_SVC active, SoM pads < 0.3 V | Pass |
| T12 | Straps R_USBOPT/R_CBL; VBATT 3.8 V +/-2 % at 3 A; VPH_PWR present | Pass |
