# Verification

> Run these from console access where possible.

## 1. Confirm devices are up

```bash
networkctl status br0
networkctl status eth0
networkctl status br0.90
```

## 2. Confirm VLAN membership (kernel view)


```bash
bridge vlan show
```

Expect:

- eth0 has the allowed VLANs (tagged)
- br0 shows VLAN 90 as self (so br0.90 receives traffic)
- VM ports (vnetX) show VLAN membership matching libvirt XML

Figure 1 (zones C and D) is what “correct” looks like: `eth0` tagged with 10/20/40/90/110/120, `br0`
with VLAN 90 as `self`, and each `vnet*` port untagged on exactly one VLAN. See
[`architecture.md`](architecture.md#topology) for the zone-to-file mapping.

```bash
root@host:~# bridge vlan show
port              vlan-id
eth0              1 PVID Egress Untagged
                  10
                  20
                  40
                  90
                  110
                  120
br0               1 PVID Egress Untagged
                  90
vnet0             40 PVID Egress Untagged
vnet1             10 PVID Egress Untagged
vnet2             20 PVID Egress Untagged
vnet3             40 PVID Egress Untagged
vnet4             90 PVID Egress Untagged
vnet5             110 PVID Egress Untagged
vnet6             120 PVID Egress Untagged
```

## 3. Confirm routing on VLAN 90

```bash
ip addr show br0.90
ip route
```


## 4. Packet sanity

```bash
sudo tcpdump -eni br0 vlan 90
```


## 5. Common failure modes

- No connectivity on VLAN 90: missing Self=yes on br0 or VLAN not allowed on trunk
- VM can’t reach network: VM port VLAN tag mismatch or VLAN not allowed on eth0
- Host loses connectivity after restart: wrong NIC name (eth0 vs enpXsY)
- WAN (VLAN 110/120) dead **only** when the ISP box is in *bridge* mode, while router mode works:
  the usual cause is the switch port pairing on that VLAN — access/untagged toward the ISP box,
  tagged toward the host. A tagging mismatch fails silently (the guest still sends frames, nothing
  comes back), so confirm where the frames stop:
  `sudo tcpdump -eni eth0 vlan 110` on the host, then the same filter inside the router VM’s WAN NIC.