# Lab 03 — VLANs, 802.1Q Trunking & DTP

## Problem Solved (Plain Analogy)
Think of an office building with separate departments where internal department traffic stays local, while a single link between floors carries labeled envelopes for multiple departments. VLANs divide Layer 2 broadcast domains across switches, while 802.1Q trunks carry multiple VLANs over a single physical link.

## Theory
- MAC address table and flooding: A switch maps source MAC addresses to VLANs and ingress ports; unknown unicast or broadcast frames are flooded out active ports in the same VLAN (excluding the ingress port).
- Access vs 802.1Q trunk: Access ports carry untagged traffic for a single VLAN; 802.1Q trunk ports tag frames for tagged VLANs, while the **Native VLAN** is sent untagged.
- Native VLAN mismatch: If both ends of a trunk use different native VLANs (for example, `20` vs `1`), untagged frames are placed into different VLANs on each side.
- DTP: Two ports set to `dynamic auto` will not negotiate a trunk; explicitly setting `switchport mode trunk` or `switchport mode access` avoids ambiguous trunk negotiation.

## Why We Do It This Way
- Segmenting users into dedicated VLANs (`10 STAFF`, `20 IT`, `30 GUEST`) keeps broadcast domains separate.
- Using 802.1Q trunks (`switchport trunk encapsulation dot1q` / `switchport mode trunk`) between switches and toward `WLC-HQ-01` / `AP-FL1-01` carries the required VLANs (`10,20,30` or `10,20`).

## Topology
| Device | Ports / Channel | Observed Configuration | VLAN / Trunk Details |
| :--- | :--- | :--- | :--- |
| `Access-Switch-1` | `Fa0/1`, `Fa0/4` | `switchport mode access` | VLAN `10` (`STAFF`) |
| `Access-Switch-1` | `Fa0/2`, `Fa0/10` | `switchport mode access` | VLAN `20` (`IT`) |
| `Access-Switch-1` | `Fa0/3` | `switchport mode access` | VLAN `30` (`GUEST`) |
| `Access-Switch-1` | `Fa0/6` (`Link_to_AP-FL1-01`) | `switchport mode trunk` | Native VLAN `20`, allowed `10,20,30` |
| `Access-Switch-1` | `Gig0/1`, `Gig0/2` | `switchport mode trunk` | Native VLAN `1`, allowed `1-1005` (`1,10,20,30` active) |
| `Access-Switch-2` | `Fa0/1` | `switchport mode access` | VLAN `10` (`STAFF`) |
| `Access-Switch-2` | `Fa0/2` | `switchport mode access` | VLAN `20` (`IT`) |
| `Access-Switch-2` | `Po2` (`Fa0/21-22`) | `switchport mode trunk` | Native VLAN `1`, allowed `10,20` |
| `Dist-Switch-1` | `Fa0/10` (`Link_to_WLC-HQ-01`) | `dot1q`, `switchport mode trunk` | Native VLAN `20`, allowed `10,20,30` |
| `Dist-Switch-1` | `Po1` (`Fa0/1-2`), `Po2` (`Fa0/21-22`), `Gig0/2` | `dot1q`, `switchport mode trunk` | `Po2` allowed `10,20`; `Gig0/2` trunk |
| `Dist-Switch-2` | `Po1` (`Fa0/1-2`), `Gig0/2` | `dot1q`, `switchport mode trunk` | `Po1` and `Gig0/2` trunk |

## Configuration
```cisco
configure terminal
! Create and name VLANs
vlan 10
 name STAFF
vlan 20
 name IT
vlan 30
 name GUEST
exit
! Example access port on Access-Switch-1
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit
! Example trunk with Native VLAN 20 and allowed VLANs 10,20,30
interface FastEthernet0/10
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 20
 switchport trunk allowed vlan 10,20,30
exit
! Example trunk on Access-Switch-2 (Po2)
interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
```

## Verification
```cisco
show vlan brief
show interfaces trunk
show mac address-table
```
Expected output: `show vlan brief` lists `10 STAFF`, `20 IT`, `30 GUEST` on `Access-Switch-1` and `10 STAFF`, `20 IT` on `Access-Switch-2`; `show interfaces trunk` lists trunking interfaces (`Fa0/6`, `Gig0/1`, `Gig0/2` on `Access-Switch-1`; `Po2` on `Access-Switch-2`) and native/allowed VLANs; `show mac address-table` shows learned/static MAC entries per VLAN and port (such as `0030.a3d6.57ed` STATIC on `Fa0/1` VLAN 10 on `Access-Switch-1`).

## Issues Encountered & Resolution
- Native VLAN mismatch (such as Native VLAN `20` vs `1`): Causes untagged frames to be mapped to different VLANs on each end of a trunk; resolved by matching the native VLAN across both sides.
- DTP set to `dynamic auto` on both sides: Prevents trunk formation; resolved by explicitly configuring `switchport mode trunk` or `switchport mode access`.

## Exam Key Takeaways
- Unknown unicast and broadcast flooding stays within the same **VLAN** (never back out the ingress port).
- Two `dynamic auto` ports do not form a trunk, and **Native VLAN** traffic travels untagged on 802.1Q trunks.

## Self-Check Questions
- What happens when two connected switch ports are both set to `dynamic auto`?
- Why is a native VLAN mismatch (for example, `20` on one side and `1` on the other) an issue on a trunk link?
- What does `10 0030.a3d6.57ed STATIC Fa0/1` on `Access-Switch-1` indicate?

## Tricks & Quick Recall
- **Access vs. Trunk**: **Access** = *single-room key* (1 VLAN untagged for a host); **Trunk** = *multi-floor corridor* (802.1Q tags for multiple VLANs between switches/router/AP/WLC).
- **Native VLAN Rule**: Both sides of a trunk must agree on the **Native VLAN** (untagged control/default VLAN on that trunk); mismatch causes alerts and potential VLAN leakage.
- **Verify**: show vlan brief, show interfaces trunk, show interfaces <if> switchport.
- **Unused ports hardening**: set unused ports to `switchport mode access`, assign them to an unused VLAN and `shutdown` them, so nobody can plug in and join the network or negotiate a trunk.
- **Inter-VLAN routing**: VLANs cannot talk to each other without a Layer 3 gateway per VLAN: a router subinterface (`encapsulation dot1Q <id>`, router-on-a-stick) or an SVI (`interface Vlan<id>`) on a Layer 3 switch.