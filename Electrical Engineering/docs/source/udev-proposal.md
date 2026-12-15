# Vela rev-A udev Proposal

Proposed stable names for Vela carrier (owner: OS team):
- `ttyMSM0` console -> `/dev/ttyUSB0` via FT4232H ch A (udev ID_VENDOR_ID=0403, ID_MODEL_ID=6011, INTERFACE=0).
- `ttyHS1` aux -> `/dev/ttyUSB1` (interface 1).
- CAN-FD `can0` from MCP2518FD on SPI; add udev rule for `gpio-can0-term`.
- Ethernet `eth0` i226-IT; Wi-Fi `wlan0`; WWAN `wwan0` (FULL).
- GNSS `/dev/ttyHS2` and PPS `gnss0`.
These names require the contract changes in docs/contract-change-proposal.md.
