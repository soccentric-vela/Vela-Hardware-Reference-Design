# Vela rev-A PoC Network

Four FPD-Link III camera ports use PoC at 12 V, 0.3 A per port. Each port is fed from U_POC (MAX20087) through a three-stage LC/ferrite filter block L_POC (12 inductors, 3 per port) to the mini-FAKRA center conductor on J_FPD. Values follow the TI PoC calculator: series inductors >= 100 uH with Isat >= 0.5 A and AC-coupling/bias network per DS90UB960 EVM. Camera-side capacitance and return loss must be verified with the chosen FPD camera module on the first prototype. D_ESDFPD1-4 provide coax ESD on each port.
