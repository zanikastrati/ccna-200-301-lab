# Lab 05 — STP / Rapid PVST+ (RSTP)

## Why We Did This Lab
Redundant switch links provide high availability, but without Spanning Tree they create Layer 2 loops, MAC table flapping, and broadcast storms. **RSTP (Rapid PVST+)** prevents loops while converging rapidly, and ties directly to **EtherChannel** (bundling parallel links so they carry traffic together instead of one being blocked) and **HSRP** (aligning Layer 2 forwarding with the active Layer 3 gateway).

## Connections & Roles Verified
- **Dist-Switch-1** & **Access-Switch-1**: Verified running `rstp`.
- **Root Bridge**: `Dist-Switch-1` verified as Root Bridge on VLAN `10`.
- **Root Port**: `Access-Switch-1` `Gi0/1` verified as Root Port in forwarding (`FWD`) state toward the Root Bridge across VLANs `1, 10, 20, 30`.

## Process & Concrete Examples
1. **Root Bridge Election**: Switches elect the Root Bridge using the lowest **Bridge ID** (`Priority + Extended System ID (VLAN ID)`, breaking ties with the lowest base MAC address).
2. **Example — Root Bridge & HSRP Alignment**: If `Dist-Switch-1` is Root Bridge for VLAN `10` while `Dist-Switch-2` is the active HSRP default gateway for VLAN `10`, traffic from an access switch can follow a suboptimal L2/L3 path across the distribution layer. Keeping the Root Bridge and active HSRP router aligned avoids extra hops.
3. **Example — PortFast & BPDU Guard on Access Ports**: On `Access-Switch-2`, `Fa0/1` (`PC-HR`) and `Fa0/2` (`PC-SALES`) connect to end hosts, so `spanning-tree portfast` allows immediate forwarding without waiting for STP state delays. Adding `spanning-tree bpduguard enable` protects those ports: if a rogue switch sends a BPDU into `Fa0/1` or `Fa0/2`, the port immediately goes into `err-disabled`. To recover after disconnecting the rogue switch, run `shutdown` then `no shutdown` on that interface.

## Verification Commands
- `show spanning-tree`
- `show spanning-tree vlan 10`
- `show interfaces status`

## Tricks & Quick Recall
- **STP / RSTP Trick**: Think of STP as *loop traffic control* — it keeps redundant cables plugged in for backup, while blocking extra paths (Altn BLK) so broadcast frames do not spin forever.
- **Root Bridge & Port Roles**: Lower **Bridge ID** (Priority + MAC) wins Root; non-root switches pick the shortest path to Root (Root Port = FWD) and block redundant loop links (Altn BLK).
- **Verify**: show spanning-tree, show spanning-tree vlan <id>.
