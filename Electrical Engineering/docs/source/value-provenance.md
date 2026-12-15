# Vela rev-A Value Provenance

| Part / parameter | Value | Datasheet / source |
|---|---|---|
| TPS56637 feedback reference | 0.6 V | TI TPS56637 datasheet, VREF |
| TPS56637 +3V3 divider | Rtop 45.3 k, Rbot 10 k -> 3.318 V | TI TPS56637 DS, FB equation |
| TPS56637 VBATT divider | Rtop 53.6 k, Rbot 10 k -> 3.816 V | TI TPS56637 DS + C6490 VBATT 3.8 V |
| LM61495 +5V divider | Rtop 40.2 k, Rbot 10 k, VREF 1.0 V -> 5.02 V | TI LM61495 DS |
| TPS62827 +1V8 divider | Rtop 20 k, Rbot 10 k, VREF 0.6 V -> 1.80 V | TI TPS62827 DS |
| TPS62088 +1V2/+1V1/+1V0 divider | 10k/10k -> 1.2 V; 8.25k/10k -> 1.095 V; 6.65k/10k -> 0.999 V | TI TPS62088 DS |
| LM5177 +12V divider | Rtop 140 k, Rbot 10 k, VREF 0.8 V -> 12.0 V | TI LM5177 DS |
| LM5069 ILIM sense | 10 mOhm 2512 -> 6 A | LM5069 DS current-limit equation |
| LT9611UXC REXT | 7.68 kOhm 1 % | LT9611UXC DS |
| Crystal load caps | 22 pF | Crystal datasheet CL=12 pF |
| CAN termination | 120 Ohm 1206 0.5 W | ISO 11898-2 |
| Input fuse | 8 A fast 0451008.MRL | Littelfuse datasheet |
| DC TVS | SMBJ36A VR 36 V, VBR 40.0-44.2 V, VC 58.1 V | Littelfuse datasheet |
| PoE Y-cap | 1 nF 2 kV GA343QR7GD102KW01L | Murata datasheet |
| Stackup | 8-layer 1.6 mm, 0.5/1 oz, Isola 370HR or equal, ENIG | EE §11.1 |
