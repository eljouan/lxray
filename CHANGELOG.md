# Changelog

The current version of LXRAY. Its packages are on the
[Releases](https://github.com/eljouan/lxray/releases) page.

## 1.3.0 (2026-11-30)

Fixes found by a new automatic test suite of the rules, and Oracle Linux 7 to 10 tested.

### Fixed

- `--fail-on` was inverted: `--fail-on warning` ignored critical findings, and `--fail-on critical` failed on a simple information. It now fails at the requested level and above.
- A degraded RAID array is detected from `/proc/mdstat` alone (a mirror shown as `[2/1] [_U]` could be reported healthy).
- The system trust store (a list of certificate authorities) is no longer reported as an expired TLS certificate. Seen on Oracle Linux 8.
- No "unknown option" text in the snapshot on systems with OpenSSH older than 9.2 (Oracle Linux 7 and 8).

### Added

- Oracle Linux 10 in the end-of-support table.

### Tested

- 42 automatic tests of the rules (full disk, degraded RAID, memory, DNS, SSH, certificates, end of support, partial audits, score).
- Oracle Linux 7.9, 8.10, 9.9 and 10.3, as root and without root.

### Known limits

- Oracle Linux 7: the RPM does not install (its dependencies use a syntax that version does not read). Use the archive.
