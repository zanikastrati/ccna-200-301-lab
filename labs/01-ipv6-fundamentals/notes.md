# Lab 01 — Network Fundamentals & IPv6

## Why We Did This Lab
Before configuring VLANs, switching loops, link bundling, or routing, we verify foundational networking concepts: how frames/packets move across layers, how IPv4/IPv6 addressing works, and how interface states (`up/up` vs `administratively down/down`) behave during troubleshooting.

## Connections & Scope
- **Device & Interface**: Router interface `GigabitEthernet0/0` tested for operational status and IPv6 address assignment (`2001:DB8:1::1` global address + `FE80::...` link-local address).

## Key Concepts & Concrete Examples
1. **IPv6 Structure & Scopes**: IPv6 uses 128-bit addresses written as eight 16-bit hextets. Every IPv6-enabled interface has a **link-local address** (`fe80::/10`) for local link communication (such as neighbor discovery and routing protocol hellos) and can also carry a **global unicast address** (such as `2001:DB8:1::1`) for routable reachability.
2. **Example — `ipv6 unicast-routing` & Interface States**: A router does not forward IPv6 packets between interfaces until `ipv6 unicast-routing` is enabled. If an interface is administratively disabled (`shutdown`), its status becomes `administratively down / down` until `no shutdown` brings Layer 1 and Layer 2 (`up/up`) active.
3. **Subnetting & Segmentation**: Splitting address space into smaller subnets/VLANs reduces broadcast domains and keeps departments organized as the network grows.

## Verification Commands
- `show ip interface brief`
- `show ipv6 interface brief`
