# Changelog

## Unreleased

- Work continues in [rt-ac68u-openwrt](https://github.com/massimomazzariol/rt-ac68u-openwrt) (January 2027), a complete OpenWrt 25.12.7 image
  based on b43-next. What changed is explained there. No code changes here.
- The finding about the RX channel word of microcode 784.2 is now a b43-next patch in that repository,
  used only in its test image.
- Documentation: CHANGELOG, KNOWN-ISSUES, SECURITY and ROADMAP added.
- Reproducibility check (2026-12-07): the v0.1.0 patches rebuilt with the
  official OpenWrt 25.12.5 bcm53xx SDK give a module whose functions are all
  identical to the validated release module. The file hash differs: build paths,
  the backports init stub, and the SDK kernel configuration (see KNOWN-ISSUES).

## v0.1.0 - 2026-09-27

First public release: receive-only BCM4360 2.4 GHz support for b43 on the
ASUS RT-AC68U (OpenWrt 25.12.5, Linux 6.12.94, mac80211 backports 6.18.26,
b43 microcode 784.2).

- Patches 820 and 900-905 for the OpenWrt mac80211 package, plus the OpenWrt
  packaging patch for the `B43_PHY_AC` option.
- External hardware-data packages loaded through `request_firmware()`. The device
  is rejected when they are missing or invalid.
- Host tests for the data loader (31/31).
- Hardware validation of the exact release module
  (sha256 `0deab632d5494b028b1f760e39150248c0f00c14d19f6475b9b9126a521660d5`):
  see [docs/VALIDATION.md](docs/VALIDATION.md).

Changes after v0.1.0 (2026-09-27 to 2026-10-04) are documentation, photos and
license notices. In the patches only the SPDX identifiers of patches 900 and 901
changed (to GPL-2.0-or-later); no code changed.
