
## Topology

<p align="center">
  <a href="network-vlan.svg"><img src="network-vlan.png" width="900" alt="Layered diagram: a physical switch reaches eth0 over an 802.1Q multi-VLAN trunk. The VLAN-aware Linux bridge br0 filters VLANs 10, 20, 40, 90, 110 and 120 in the kernel and switches them to the vnet access ports of the KVM guests. br0.90 gives the host an IP on VLAN 90; the router/firewall VM holds one access NIC per VLAN (90 = LAN, 110/120 = WAN)."></a>
</p>

*Figure 1 — source of truth is [`network-vlan.svg`](network-vlan.svg); the PNG is a 2× render of it
(2880×1800). [`network-vlan.html`](network-vlan.html) is a thin viewer for the SVG.*

The diagram reads top-down, from the physical trunk to the guest access ports and the host's own
L3 presence. Each zone maps to concrete files:

| Zone | Layer | What it is | Where it lives |
| ---- | ----- | ---------- | -------------- |
| **A** | physical | Switch/vSwitch port carrying the 802.1Q trunk, every VLAN tagged | switch config — out of scope of this repo |
| **B** | host | The Linux host: one physical NIC, declarative configuration | `systemd-networkd/` |
| **C** | L2 (kernel) | `eth0` enslaved to `br0`; VLAN filtering per port, no native VLAN | [`10-br0.netdev`](../systemd-networkd/10-br0.netdev), [`10-br0.network`](../systemd-networkd/10-br0.network), [`10-eth0.network`](../systemd-networkd/10-eth0.network) |
| **D** | hypervisor | Guest NICs on `vnet*` ports, each an access port tagged by libvirt | [`libvirt/`](../libvirt/) |
| **E** | L3 (host) | `br0.90`: host IP presence on VLAN 90, no inter-VLAN routing | [`20-br0.90.netdev`](../systemd-networkd/20-br0.90.netdev), [`20-br0.90.network`](../systemd-networkd/20-br0.90.network) |

VLANs carried on the trunk (`eth0`) are VLAN 10/20/40 (bridged, L2 only), VLAN 90 (internal LAN +
host L3) and VLAN 110/120 (WAN side). The per-VLAN roles are in
[`writeup.md`](writeup.md#vlan-layout).

## High-level intent

The host acts like:
- a small VLAN-aware L2 switch (`br0`)
- plus one routed “SVI-like” interface for management (`br0.90`)

VM isolation is enforced by the host bridge VLAN filtering and libvirt VLAN tags.

## Components

### Physical uplink (`eth0`)
- 802.1Q trunk to switch/vSwitch
- Allowed VLAN list defined explicitly in `10-eth0.network`

### VLAN-aware bridge (`br0`)
- Kernel bridge with VLAN filtering enabled
- VLAN membership enforced per-port
- No implicit/native VLAN

### Routed VLAN interface (`br0.90`)
- Host gets an IP on VLAN 90 (management)
- Default gateway typically on VLAN 90

## Responsibilities (L2 vs L3)

### Layer 2
- VLANs are switched inside the host (kernel bridge fast-path)
- VM ports are treated as access ports or trunks (via libvirt XML + bridge VLAN filtering)

### Layer 3
- Host routes only VLAN 90 (management)
- If you add inter-VLAN routing, document it explicitly (don’t let it “accidentally happen”)

## Security boundary notes (minimal)

- VLAN separation relies on correct trunk configuration + correct bridge VLAN membership.
- `STP=no` is safe only if you’re sure you have no L2 loops.