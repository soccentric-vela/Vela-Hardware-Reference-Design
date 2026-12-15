# FT4232H Service EEPROM

U_FTEE (93LC56BT-I/OT) stores the FTDI USB descriptors for the service port: product string "Vela-SVC", serial number programmed per unit at factory test. Connections: EECS/FT_EECS, EECLK/FT_EECLK, EEDATA/FT_EEDATA; VCC +3V3_SVC; GND. No external pull-ups required per FT4232H datasheet. Production script writes serial and device ID during factory programming (docs/factory-flash.md).
