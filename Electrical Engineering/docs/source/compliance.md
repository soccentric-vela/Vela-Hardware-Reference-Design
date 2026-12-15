# Vela rev-A Compliance

| Area | Standard | Evidence / design mitigation |
|---|---|---|
| Safety | IEC/UL 62368-1, IEEE 802.3bt | Metal enclosure is fire enclosure; LM5069 limits 6 A / OVP 40.5 V; PoE Class 6; 60 C touch limit |
| EMC | CISPR 32 Class B, FCC Part 15 B | Continuous gasketed lid/plates, bonded base, no lid slots, PoE 1500 V barrier |
| Radio | RED 2014/53/EU, FCC Part 15 C/E | WCN6856 module grant 2AOHHTURBOX-C6490; 5G module approvals; co-location analysis in docs/radio.md |
| USB | USB-PD 3.0 sink, USB-C 1.5 A source | TPS25750 configuration docs/pd-config.json; TPS2553 current limits |
| Cyber | ETSI EN 303 645, IEC 62443-4-2 | SLB9672 TPM 2.0 + QCS6490 secure boot |
| Climate | IEC 60068-2-1/-2/-30/-6/-27 | M.2 screwed, FPC latched, heavy parts staked |
| Materials | RoHS 3, REACH, WEEE | All parts RoHS; compliance declarations in docs/compliance/ |
