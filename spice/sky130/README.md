# SKY130 extraction for tgate_sky130

The decks that produce the constants in config/technology/tgate_sky130.json,
on the SkyWater SKY130 open PDK (sky130_fd_pr, tt corner, 1.8 V), at the
sizing the tgate cell uses: nfet w=1.0 um, pfet w=2.0 um, l=0.15 um.

    ngspice -b extract.sp    c_dev_ff (2.16), c_diff_ff (0.86)
    ngspice -b ron_dc.sp     on resistance across the swing; mean 3.2 kohm

c_out_ff (1.68) is the liberty D-pin capacitance of
sky130_fd_sc_hd__dfxtp_1, a primary output feeding a pipeline register.

sky130ize.py turns a --spice-gen deck into a measurement deck: it swaps the
stub models for the sky130 devices above, puts c_out on both rails of every
primary output, rescales the power-clock ramp, and measures the energy the
four clock sources deliver over the steady cycles.

    python3 sky130ize.py c432.sp c432_10ns.sp 10 2 1.68

sky130ize.py takes the model library as an optional last argument, else
from $SKY130_LIB, else from ~/.ciel/sky130A where `ciel` installs it. The
extraction decks expect that location too; edit their .lib line for another.
Tested with ngspice 42.

Measured against the model with this file (capped cycle energy, since
--spice-gen writes the capped map, vs twice the up-ramp energy at 10 ns).
The generated decks leave the pMOS bulk floating: VDDB inside RNS_TG is not a
port and is not declared global, so each instance gets its own bulk node.
sky130ize.py keeps the deck as generated; adding `.global VDDB` ties it, which
is how the constants above were extracted.

                     bulk floating        bulk tied
    c17     0.1335 vs 0.1302 pJ  1.03     vs 0.150 pJ  0.89
    c432    6.28   vs 6.02 pJ    1.04     vs 7.09 pJ   0.89
    chain   0.2843 vs 0.2207 pJ  1.29     vs 0.272 pJ  1.04

chain is y = ((a^b)&(c^d)) ^ ((e^f)|(g^h)), two levels.

c_diff_ff is a first-order term: it bills two terminals for every device,
every cycle. It is close on c17 and c432 and 29 percent high on the
two-level chain, so it is a starting point rather than an exact count.
