# Security

## Reporting

Please report security problems privately through GitHub's
"Report a vulnerability" (private vulnerability reporting) on this
repository, not in public issues.

## Scope

- The patch series, the hardware-data loader (patch 905) and the tools in this
  repository.
- The loader parses externally supplied files. Malformed packages must be
  rejected without memory-safety errors. The host tests in
  `tests/data-loader/` run it under AddressSanitizer and UBSan.

## Out of scope

- Upstream b43, mac80211 and OpenWrt issues not introduced by these patches:
  report them upstream.
- The proprietary b43 microcode.
