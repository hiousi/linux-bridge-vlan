# VLAN-aware Linux bridge with systemd-networkd (and isolated VMs)

I got tired of the "spaghetti" that comes with creating a dozen separate br0.10, br0.20 interfaces on my KVM hosts. I also wanted to move away from Open vSwitch (OVS) complexity while still getting proper VLAN isolation for my VMs.

This repo is a reproducible pattern for using the VLAN-aware Linux bridge. It treats a Linux host like a managed switch: one bridge (br0) that handles all the tagging, filtering, and trunking directly in the kernel fast path.

The goal is operational clarity, no SDN overlays, no external switching daemons, just explicit architecture built on kernel primitives.



**Architecture**
- physical `eth0` as an 802.1Q trunk
- bridge `br0` as a VLAN-aware Linux bridge (`VLANFiltering=yes`)
- management VLAN 90 routed on the host via `br0.90`
- isolation of guest VMs connected to `br0` with VLAN separation enforced on the host side (libvirt VLAN tags)





## Full Documentation

The complete architectural explanation and configuration walkthrough is here:   
→ [Complete Architecture Guide](docs/writeup.md)


## Network schema

<p align="center">
  <a href="docs/network-vlan.svg"><img src="docs/network-vlan.png" width="900" alt="Layered diagram: a physical switch reaches eth0 over an 802.1Q multi-VLAN trunk. The VLAN-aware Linux bridge br0 filters VLANs 10, 20, 40, 90, 110 and 120 in the kernel and switches them to the vnet access ports of the KVM guests. br0.90 gives the host an IP on VLAN 90; the router/firewall VM holds one access NIC per VLAN (90 = LAN, 110/120 = WAN)."></a>
</p>

*Figure 1 — one physical NIC, six VLANs, kernel-side switching. Full size:
[SVG](docs/network-vlan.svg) · [HTML view](docs/network-vlan.html). Zone-by-zone mapping to config
files: [`docs/architecture.md`](docs/architecture.md#topology).*

## Why this exists (DevOps angle)

- Declarative networking configuration (`/etc/systemd/network`) you can track in Git
- Reproducible host setup (install script)
- Clear verification steps (verification script)
- Easy to extend into **Ansible/GitOps**

## Contents

- [`docs/architecture.md`](docs/architecture.md) — topology + responsibilities (L2 vs L3)
- [`docs/network-vlan.svg`](docs/network-vlan.svg) — architecture diagram (source of truth, also as [PNG](docs/network-vlan.png) / [HTML](docs/network-vlan.html))
- [`docs/decisions.md`](docs/decisions.md) — design tradeoffs & rationale
- [`docs/writeup.md`](docs/writeup.md) — full write-up and deep dive
- [`docs/verification.md`](docs/verification.md) — how to validate the setup
- [`systemd-networkd/`](systemd-networkd/) — config files to deploy on the host
- [`libvirt/`](libvirt/) — example VM NIC definitions (access VLAN and trunk)
- [`scripts/`](scripts/) — install + verify helpers

## Quick start (host)

> ⚠️ Networking changes can lock you out. Use console access or out-of-band management.

1) Copy files into `/etc/systemd/network/` (see [`scripts/install-networkd-config.sh`](scripts/install-networkd-config.sh))
2) Restart networkd:
```bash
sudo systemctl restart systemd-networkd
```
3) Verify
```bash
./scripts/verify.sh
```
