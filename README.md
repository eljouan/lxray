# LXRAY

**The X-ray for Linux servers.** All Linux Flavours Servers Diagnostics.

L for Linux, XRAY for the X-ray: like a radiograph, LXRAY looks inside a running
server without touching it, and shows what is healthy, what is failing and why.

LXRAY reads the real state of a Linux server (identity, hardware, CPU and memory,
storage and RAID, network, firewall, kernel, services, packages, security, logs,
databases, containers and applications) and writes a scored HTML report with the
evidence for each problem and the fix to apply.

- It reads your real system: every finding comes from what the machine holds.
- No agent, no account, no cloud service, and no Internet connection needed.
- Read-only: it changes nothing on the machine it examines.
- Free to use, for personal and commercial purposes. See [LICENSE](LICENSE).

Project page: https://jouan.us/upstream/en/lxray/

## Install

The packages are published in a signed repository. Once the key is installed, `apt` and
`dnf` verify and update them like any other package.

### Debian, Ubuntu and derivatives

```
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://jouan.us/upstream/packages/jouan.gpg | sudo tee /etc/apt/keyrings/jouan.gpg >/dev/null
curl -fsSL https://jouan.us/upstream/packages/jouan.sources | sudo tee /etc/apt/sources.list.d/jouan.sources >/dev/null
sudo apt update
sudo apt install lxray
```

### RHEL, Oracle Linux, AlmaLinux, Rocky, Fedora

```
sudo curl -fsSL -o /etc/yum.repos.d/jouan.repo https://jouan.us/upstream/packages/jouan.repo
sudo dnf install lxray
```

`dnf` shows the key fingerprint once and asks for confirmation. It must be
`2045 3DAF 3BD4 BDC9 B035 1D19 3F70 F7EA 1C48 682C`.

### openSUSE, SLES

```
sudo rpm --import https://jouan.us/upstream/packages/jouan.asc
sudo curl -fsSL -o /etc/zypp/repos.d/jouan.repo https://jouan.us/upstream/packages/jouan.repo
sudo zypper install lxray
```

The repositories always install the latest version; a system update moves existing
machines to it.

### Alpine, Arch Linux and other distributions

Without a native package, LXRAY installs from the signed archive. It needs `bash`,
`python3` and `tar` (Alpine: `apk add bash python3 tar`; Arch: `pacman -S python`).

```
curl -fsSLO https://github.com/eljouan/lxray/releases/download/v1.3.0/lxray-1.3.0-linux.tar.gz
tar -xzf lxray-1.3.0-linux.tar.gz
sudo ./lxray-1.3.0/packaging/install.sh
sudo lxray deps --install
```

The archive does not update itself: for a new version, repeat these steps.
`packaging/uninstall.sh` removes LXRAY.

### Manual download

Download the package from the [Releases](https://github.com/eljouan/lxray/releases) page.
Check it against `SHA256SUMS`, and against its `.asc` signature with the public key
`jouan.asc`.

```
sudo apt install ./lxray_1.3.0_all.deb       # Debian, Ubuntu
sudo dnf install ./lxray-1.3.0-1.noarch.rpm  # RHEL family, Fedora
sudo zypper install ./lxray-1.3.0-1.noarch.rpm   # openSUSE, SLES
```

## Versions

| Version | Date | What changed |
|---|---|---|
| [1.3.0](https://github.com/eljouan/lxray/releases/tag/v1.3.0) | 2026-11-30 | Fixes for `--fail-on`, degraded RAID detection and a false expired-certificate finding; Oracle Linux 7 to 10 tested. |
| [1.2.1](https://github.com/eljouan/lxray/releases/tag/v1.2.1) | 2026-11-25 | Fix for partial audits: modules that were not collected are no longer analysed and are listed as not evaluated. |
| [1.2.0](https://github.com/eljouan/lxray/releases/tag/v1.2.0) | 2026-11-23 | HTML report redesigned as an enterprise infrastructure audit report. |
| [1.1.0](https://github.com/eljouan/lxray/releases/tag/v1.1.0) | 2026-11-23 | Complete snapshot without root, package for openSUSE and SLES, 14 distributions tested. |
| [1.0.0](https://github.com/eljouan/lxray/releases/tag/v1.0.0) | 2026-11-22 | First public version: snapshot, scored report, signed packages. |

Full notes for each version: https://jouan.us/upstream/en/lxray/versions/

## Compatibility

What was actually installed and run, version by version.

| Distribution | Install | 1.3.0 | 1.2.1 | 1.2.0 | 1.1.0 | 1.0.0 |
|---|---|---|---|---|---|---|
| Debian 11 | .deb package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| Debian 12 | .deb package | Tested (package) | Not tested | Tested (package) | Tested (package) | Tested |
| Debian 13 | .deb package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| Ubuntu 22.04 | .deb package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| Ubuntu 24.04 | .deb package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| Oracle Linux 7 | archive | Tested (archive) | Not tested | Not tested | Not tested | Not tested |
| Oracle Linux 8 | .rpm package | Tested (package) | Tested | Not tested | Not tested | Not tested |
| Oracle Linux 9 | .rpm package | Tested (package) | Tested | Not tested | Not tested | Not tested |
| Oracle Linux 10 | .rpm package | Tested (package) | Not tested | Not tested | Not tested | Not tested |
| AlmaLinux 8 | .rpm package | Tested (package) | Not tested | Tested (package) | Tested (package) | Tested |
| AlmaLinux 10 | .rpm package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| Rocky Linux 9 | .rpm package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| Fedora 43 | .rpm package | Not tested | Not tested | Tested (package) | Tested (package) | Not tested |
| Fedora 45 | .rpm package | Tested (package) | Not tested | Not tested | Not tested | Not tested |
| openSUSE Leap 15.6 | .rpm package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| openSUSE Leap 16.0 | .rpm package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| openSUSE Tumbleweed | .rpm package | Tested (package) | Not tested | Tested (package) | Tested (package) | Not tested |
| SLES 15 SP6 | .rpm package | Not tested | Not tested | Not tested | Dependencies checked | Not tested |
| Alpine 3.22 | archive | Not tested | Not tested | Tested (archive) | Tested (archive) | Not tested |
| Alpine 3.24 | archive | Tested (archive) | Not tested | Not tested | Not tested | Not tested |
| Arch Linux | archive | Tested (archive) | Not tested | Tested (archive) | Tested (archive) | Not tested |

- **Tested (package)**: installed from the signed package with the distribution's own package manager, then a full audit as root and without root.
- **Tested (archive)**: same test, installed from the signed archive.
- **Tested**: installed and run as root.
- **Dependencies checked**: the distribution's package manager resolves every dependency; the tool has not been run there yet.
- **Not tested**: no test for that version, which does not mean it is incompatible.

Oracle Linux 7 installs from the archive: its package manager cannot read the RPM.

## Usage

```
sudo lxray run                 # audit this server and build the HTML report
sudo lxray run -p quick        # faster audit, lighter collection
sudo lxray run -p full         # most detailed audit
lxray analyze <snapshot>       # build the report again from an existing snapshot
lxray deps                     # show which diagnostic tools are missing
lxray deps --install           # install them
lxray version
```

The report is written to `/var/tmp/lxray-HOST-DATE/report/lxray-report.html`. It gives a score out of 100,
then every finding with its evidence and the fix to apply. `--format html,md,json,txt` chooses the formats.

Run as root for a complete audit. Without root, LXRAY still runs: the report lists what it could not read
and how to give access. Those checks are shown as "not evaluated" and never count as passed.

### In scripts and monitoring

```
lxray analyze <snapshot> --fail-on critical     # exit code 2 when a critical finding exists
lxray analyze <snapshot> --fail-on warning      # exit code 2 on a warning or worse
```

| Exit code | Meaning |
|---|---|
| 0 | Audit complete |
| 2 | `--fail-on`: a finding at the requested level, or worse, exists |
| 3 | Partial audit (run without root) |

### From a Node.js application

The official package runs audits and reads the reports from your application, keeps a history,
sends alerts and exports a fleet inventory:

```
npm install @ejouan/lxray
```

Documentation: https://www.npmjs.com/package/@ejouan/lxray

## Privacy

LXRAY only reads: it changes nothing on the server. Secrets, MAC addresses, UUIDs and e-mail addresses
are masked in the snapshot unless `--no-redact` is given; add `--redact-ips` to mask IP addresses too.
Nothing is ever sent anywhere: the snapshot and the report stay on your machine.

## Support and contact

- Report a problem: [open an issue](https://github.com/eljouan/lxray/issues/new/choose).
- Security problem: see [SECURITY.md](SECURITY.md), never in a public issue.
- Every change, version by version: [CHANGELOG.md](CHANGELOG.md).
- Contact: El Mehdi Jouan, **ej@jouan.us**

## License

Free to use. All rights reserved by El Mehdi Jouan. See [LICENSE](LICENSE).
