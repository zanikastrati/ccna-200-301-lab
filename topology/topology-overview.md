# CCNA 200-301 Lab Topology — Full Baseline (From Start to Current State)

## Purpose of This Document

![Enterprise Lab Topology](topology.png)

This file documents the physical/logical connections, VLAN assignments, protocols, and verification states built across the Packet Tracer lab from the beginning up to the current LACP (`Po1` & `Po2`) milestone.

## Devices in Topology
- **Edge-Router**: Edge/perimeter router used for interface and IPv6 checks (`GigabitEthernet0/0` verified `[up/up]` with link-local `FE80::...` and global `2001:DB8:1::1`).
- **Dist-Switch-1**: Distribution layer switch; acts as RSTP Root Bridge (verified on VLAN 10); runs `Po1(SU)` LACP to `Dist-Switch-2`, `Po2(SU)` LACP trunk to `Access-Switch-2`, `Fa0/10` trunk (Native VLAN 20, allowed `10,20,30`) to `WLC-HQ-01`, and `Gig0/2` trunk.
- **Dist-Switch-2**: Distribution layer switch paired with `Dist-Switch-1` over `Po1(SU)` LACP (`Fa0/1(P)`, `Fa0/2(P)`); OSPF cleanup planned in the routing phase.
- **Access-Switch-1**: Access layer switch with `Fa0/1-3` (access VLANs 10/20/30), `Fa0/6` (trunk, Native VLAN 20), `Gig0/1-2` (trunks, Native VLAN 1), and `Gi0/1` as RSTP Root Port (`FWD`).
- **Access-Switch-2**: Access layer switch connected to `Dist-Switch-1` via `Po2(SU)` (`Fa0/21 - 22`, LACP `active`, 802.1Q trunk, allowed VLANs `10,20`), with `Fa0/1` -> `PC-HR` (VLAN 10 `STAFF`) and `Fa0/2` -> `PC-SALES` (VLAN 20 `IT`).
- **WLC-HQ-01** & **AP-FL1-01**: Wireless LAN Controller and Access Point integrated with the lab infrastructure.

## Cable, Port & Logical Connections
| Source Device | Port / Channel | Destination Device | Port / Channel | Role / Protocol | Key Details & Verification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Edge-Router | Gi0/0 | Lab / Upstream Segment | — | Routed / IPv6 | Verified `[up/up]`, `FE80::...` link-local & `2001:DB8:1::1` global |
| Dist-Switch-1 | Fa0/1 - Fa0/2 (`Po1`) | Dist-Switch-2 | Fa0/1 - Fa0/2 (`Po1`) | EtherChannel LACP | Verified `Po1(SU)` with `Fa0/1(P)` and `Fa0/2(P)` |
| Dist-Switch-1 | Fa0/10 | WLC-HQ-01 | — | 802.1Q Trunk | Native VLAN 20; allowed VLANs `10,20,30` |
| Dist-Switch-1 | Gig0/2 | Connected Switch/Layer | — | 802.1Q Trunk | Native VLAN 1 |
| Dist-Switch-1 | Fa0/21 - Fa0/22 (`Po2`) | Access-Switch-2 | Fa0/21 - Fa0/22 (`Po2`) | EtherChannel LACP (`active`) | Verified `Po2(SU)` with `Fa0/21(P)`, `Fa0/22(P)`; allowed VLANs `10,20` |
| Access-Switch-1 | Fa0/1 - Fa0/3 | End Devices / VLANs | — | Access Ports | Assigned to VLANs `10`, `20`, `30` |
| Access-Switch-1 | Fa0/6 | Connected Switch | — | 802.1Q Trunk | Native VLAN 20 |
| Access-Switch-1 | Gig0/1 - Gig0/2 | Distribution / Upstream | — | 802.1Q Trunks | Native VLAN 1; `Gi0/1` verified as RSTP Root Port (`FWD`) |
| Access-Switch-2 | Fa0/1 | PC-HR | FastEthernet0 | Access Port (VLAN 10 `STAFF`) | `switchport mode access`, VLAN 10, PortFast + BPDU Guard |
| Access-Switch-2 | Fa0/2 | PC-SALES | FastEthernet0 | Access Port (VLAN 20 `IT`) | `switchport mode access`, VLAN 20, PortFast + BPDU Guard |

## VLAN & Addressing Summary
- **VLAN 10 (`STAFF`)**: Staff access segment (`PC-HR` on `Access-Switch-2` `Fa0/1`; `Access-Switch-1` VLAN 10) and carried over trunks (`10,20` on `Po2`; `10,20,30` on `Fa0/10`).
- **VLAN 20 (`IT`)**: IT access segment (`PC-SALES` on `Access-Switch-2` `Fa0/2`; `Access-Switch-1` VLAN 20), also used as Native VLAN 20 on specific trunk ports (`Fa0/6` on `Access-Switch-1`, `Fa0/10` on `Dist-Switch-1`).
- **VLAN 30**: Additional lab VLAN present in switch port/trunk configuration (`10,20,30`).
- **IPv6 Example**: Global unicast `2001:DB8:1::1` paired with automatic/configured `FE80::...` link-local address on `GigabitEthernet0/0`.
