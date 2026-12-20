# Changelog

The current version of LXRAY. Its packages are on the
[Releases](https://github.com/eljouan/lxray/releases) page; the apt, dnf and zypper repositories install it.

## 1.4.1 (2026-12-20)

The report is now on a black background, and each recommendation gives the exact command for the system
that was audited. This version also carries everything 1.4 introduced: LXRAY says where the server runs,
watches its agents and its containers, and signs its report.

### Changed in 1.4.1

- **Report.** Black background on screen. Printed, the report keeps a white page under the black band.
- **Recommendations for the audited system.** A recommendation now gives the command of the operating
  system that was audited: its package manager, its firewall, its time service, its crash kernel and audit
  packages. Before, it listed one command per family of distributions.
- **Real names.** The unit, disk, mount point, container, pod or node found by the audit replaces the
  placeholder in the command.

### Fixed in 1.4.1

- An empty floppy drive (`fd0`, common on virtual machines) is no longer reported as a storage fault.
- The finding about guest tools now reads "QEMU guest agent is not running".

### Introduced in 1.4

- **Platform.** Bare metal, virtual machine (KVM, VMware, Hyper-V, Xen, VirtualBox, WSL) or container, and the
  cloud the system runs on, recognised from the machine itself: firmware tables, hypervisor files, cloud-init.
- **Cloud instances.** On Oracle Cloud Infrastructure, Microsoft Azure, Amazon Web Services and Google Cloud:
  instance type, size, region, zone, fault domain, image, spot or preemptible capacity and the maintenance
  events announced by the provider. These facts are read from the metadata service of the instance, at its
  link-local address, one named field at a time: user data, SSH keys and credentials are never requested.
  `--no-cloud-api` skips the queries.
- **Agents.** Monitoring, management, security and cloud agents installed on the host, with their state. An
  agent enabled at boot but stopped is reported. Oracle Cloud Agent plugins, and the OS Management Hub agent
  (plugin of Oracle Cloud Agent on OCI, plugin of the Management Agent elsewhere).
- **Docker.** Every container with its state, exit code, restarts, memory kills, health, limits and
  privileges; restart loops, privileged containers, mounted Docker socket and log files over 1 GiB are reported.
- **Kubernetes** (kubeadm, k3s, RKE2, MicroK8s). Node agent, nodes not ready or under pressure, failing and
  pending pods, and the expiry of the cluster certificates.
- **Report.** New presentation with the LXRAY identity, an opening block with the reference of the audit,
  the author, the licence and the contact, and a footer on every printed page.

### Fixed

- An error message of `kubectl` is no longer read as a failing pod.
- `lxray plugins` printed empty descriptions.

### Tested

- 93 automatic tests of the rules, and 101 checks of the platform detection against stand-ins of the four
  metadata services, with three HTTP clients.
- A real Oracle Cloud Infrastructure instance (Oracle Linux 9) and a real Docker host.
- 123 archived snapshots give the same findings and the same score as with 1.4.0.
- Installed and run as root and without root on the distributions listed in the README.
- Azure, AWS and Google Cloud were tested against stand-ins of their metadata services, and Kubernetes
  against recorded cluster states.
