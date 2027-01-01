# Roadmap

Since January 2027 the remaining items continue in [rt-ac68u-openwrt](https://github.com/massimomazzariol/rt-ac68u-openwrt).

Nothing here is a commitment, and no item below is validated yet.

1. Reproducible build of v0.1.0 from a clean OpenWrt 25.12.5 SDK, with published
   hashes.
2. Comparison with b43-next (an out-of-tree b43 with an AC-PHY port), and
   contribution of findings from this work where they are new there (for example,
   the RX channel word written by microcode 784.2).
3. Hardware validation of b43-next on the RT-AC68U, receive first.
4. Transmission, station and access-point modes, and 5 GHz, only after a regulatory
   and hardware-safety review, each validated separately on hardware.
