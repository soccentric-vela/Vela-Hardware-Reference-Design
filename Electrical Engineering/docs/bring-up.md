# Vela rev-A Bring-Up

1. Inspect board for orientation of U_SOM, U_POE transformer, J_CAN, and M.2 connectors.
2. Apply current-limited 24 V DC to J_DCIN; verify VSYS, +12V, +5V, +3V3, +3V3_NVME, +3V3_5G, VBATT, +1V8, +1V2, +1V1.
3. Check +3V3_SVC from J_SVC VBUS; connect FT4232H console (ttyMSM0) and confirm EDL/button control.
4. Attach J_SVC in EDL mode via SW_EDL; QDL flash UFS image; verify UFS boot, fastboot and console.
5. Test PCIe switch enumeration: NVMe x2 and i226 x1 on 2.5GbE; USB5744 ports (2x USB-A, USB-C, M.2 B-key).
6. Test DSI->HDMI out, HDMI-in (FULL), CSI FPC cameras, FPD quad cameras with PoC, GNSS PPS, IMU/TPM, CAN-FD and audio.
7. Run thermal test per docs/test-spec.md T9 and source-policy tests T1/T10.
