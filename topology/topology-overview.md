# CCNA 200-301 Lab Topology — Current State

## Core & Distribution Layer
- **Edge-Router**: Perimeter / NAT / WAN edge router; base interface & IPv6 checks performed.
- **Dist-Switch-1**: Distribution switch; `Po1(SU)` LACP (`Fa0/1(P)`, `Fa0/2(P)`) to `Dist-Switch-2`; `Fa0/10` trunk (Native VLAN 20, allowed VLANs `10,20,30`) to `WLC-HQ-01`; `Gig0/2` trunk (Native VLAN 1); `Po2(SU)` LACP (`Fa0/21(P)`, `Fa0/22(P)`) to `Access-Switch-2`; acts as RSTP Root Bridge (verified on VLAN 10).
- **Dist-Switch-2**: Distribution switch paired with `Dist-Switch-1` over `Po1(SU)` LACP (`Fa0/1(P)`, `Fa0/2(P)`); pending OSPF cleanup in later phase.

## Access & Wireless Layer
- **Access-Switch-1**: Access switch with `Fa0/1-3` (access VLANs 10/20/30), `Fa0/6` (trunk, Native VLAN 20), `Gig0/1-2` (trunks, Native VLAN 1); `Gi0/1` selected as Root Port (`FWD`) toward Root Bridge on VLANs 1, 10, 20, 30.
- **Access-Switch-2**: Newly added access switch connected to `Dist-Switch-1` via `Port-channel2` (`Po2(SU)`, LACP `active` on `Fa0/21 - 22`, 802.1Q trunk, allowed VLANs `10,20`); hosts `PC-HR` (`Fa0/1`, access VLAN 10, PortFast + BPDU Guard) and `PC-SALES` (`Fa0/2`, access VLAN 20, PortFast + BPDU Guard).
- **WLC-HQ-01** & **AP-FL1-01**: Wireless LAN Controller and floor 1 Access Point attached to distribution/access infrastructure.
