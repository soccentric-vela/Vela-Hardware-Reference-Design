# Vela rev-A Factory Flash Procedure

1. Fixture connects to J_SVC (USB-C service), J_FC? no; uses pogo pads for SW_PWR, SW_EDL, FORCED_USB_BOOT and GND.
2. Assert SW_EDL (EDL_REQ# low) and SW_PWR (PHONE_ON_N low) to force forced USB boot; verify USB enumeration in QDL mode (VID 05C6).
3. Run QFIL/QDL with the signed UFS firehose programmer and factory image; target UFS LUN0 (`sda`), not SD.
4. Flash bootloader, UEFI/ABL, Linux rootfs and carrier DT (qcs6490-vela.dts); write serial/MAC/QR into EEPROM and TPM provisioning blobs as configured.
5. Optionally burn customer secure-boot fuses after provisioning; verify console on FT ch A (ttyMSM0) and fastboot/adb.
6. Program EEPROM board-ID (0x50) with product "Vela", revision "rev-A", serial number; record in production database.
