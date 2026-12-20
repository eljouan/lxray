# Changelog

The current version of LXRAY. Its packages are on the
[Releases](https://github.com/eljouan/lxray/releases) page; the apt, dnf and zypper repositories install it.

## 1.4.0 (2026-12-20)

LXRAY now says where the server runs, watches its agents and its containers, and signs its report.

### Added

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

- 85 automatic tests of the rules, and 101 checks of the platform detection against stand-ins of the four
  metadata services, with three HTTP clients.
- A real Oracle Cloud Infrastructure instance (Oracle Linux 9) and a real Docker host.
- 145 snapshots taken by the previous versions give the same analysis as before.
- Installed and run as root and without root on the distributions listed in the README.
- Azure, AWS and Google Cloud were tested against stand-ins of their metadata services, and Kubernetes
  against recorded cluster states.
