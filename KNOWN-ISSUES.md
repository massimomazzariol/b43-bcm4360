# Known issues

Status of the v0.1.0 patch series on the tested ASUS RT-AC68U.

| Issue | Effect | Status |
|---|---|---|
| `b43_rate_memory_init()` warning on every interface bring-up | Backtrace in the log. The AC-PHY case is missing, so the legacy rate table is not written. Reception is not affected. | Open. Another AC-PHY port (b43-next) handles AC-PHY there without writing the legacy table. |
| BCM2069 rev 4 calibration-completion notices (three cores) | Log notices only | Open, not understood |
| 5 GHz device (second BCM4360) rejected with `-95` | No 5 GHz support | By design in v0.1.0 |
| No transmission | No association, no AP mode, no active scan | By design in v0.1.0 |
| Weak networks (about -80 dBm and below) lose some beacons | Fewer scan results at the edge of range | Open. Sensitivity was not measured against a reference receiver. |
| `crsminpower` left at its default | High CRS glitch counts on empty channels | Open |
| Board-specific values (eLNA gain, T/R loss) come from the data package, not measured at runtime | Other boards are rejected | By design |
| The official OpenWrt 25.12.5 SDK kernel is built without `CONFIG_KALLSYMS`; a kernel built from source may enable it | `struct module` differs, but the version magic is the same, so the kernel does not refuse a mismatched module | Build the module against the exact kernel configuration it will run on. Do not mix SDK-built modules with a self-built kernel. |
| Only one unit tested | No statement about other RT-AC68U revisions | Open |
