# Lab 08 — OSPF (Single Area 0)

## Problem Solved (Plain Analogy)
Think of a dynamic road map shared across routers and multilayer switches so that whenever a subnet or link changes, every device updates its shortest path automatically instead of relying solely on manual map entries. OSPF (Open Shortest Path First) exchanges link-state information within Area 0 to compute loop-free IPv4 routes dynamically.

## Theory
- **OSPF Link-State Routing (`router ospf 1`, Area 0)**: Routers/Layer 3 switches form neighbor adjacencies (`FULL` on point-to-point/broadcast links or `FULL/DR` and `FULL/BDR` on multi-access segments), exchange Link-State Advertisements (LSAs), build a Link-State Database (LSDB), and run the Dijkstra SPF algorithm to populate routes (`O`, default administrative distance `110` in Cisco IOS).
- **Router ID**: A 32-bit identifier in dotted-decimal format (such as `1.1.1.1` on `Edge-Router`, `2.2.2.2` on `Dist-Switch-1`, and `3.3.3.3` on `Dist-Switch-2`).
- **Wildcard Masks in `network` Statements**: A wildcard mask identifies which bits of the network address must match (`0` = must match, `255` = ignore); for example, `0.0.0.3` matches a `/30` point-to-point subnet, whereas `0.0.0.255` matches a `/24` prefix.
- **`passive-interface`**: Suppresses OSPF `Hello` packets on a specified interface (such as `Vlan30`), preventing unwanted neighbor formation on that subnet while still advertising the connected network.

## Why We Do It This Way
- Running OSPF process `1` in `area 0` across `Edge-Router`, `Dist-Switch-1`, and `Dist-Switch-2` advertises the transit subnets (`10.0.0.0/30`, `10.0.1.0/30`) and internal VLAN subnets (`192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`) dynamically.
- Configuring `passive-interface Vlan30` on `Dist-Switch-1` and `Dist-Switch-2` avoids sending OSPF `Hello` packets into the guest VLAN.

## Topology
| Device | OSPF Process / Router ID | Advertised Networks (Area 0) | Observed OSPF / Interface Details |
| :--- | :--- | :--- | :--- |
| `Edge-Router` | `ospf 1`, ID `1.1.1.1` | `10.0.0.0 0.0.0.3`, `10.0.1.0 0.0.0.3` | `Gi0/0` (`10.0.0.2/30`), `Gi0/1` (`10.0.1.2/30`), `Gi0/2` (`8.8.8.1/24`), `log-adjacency-changes` |
| `Dist-Switch-1` | `ospf 1`, ID `2.2.2.2` | `10.0.0.0 0.0.0.3`, `192.168.10.0 0.0.0.255`, `192.168.20.0 0.0.0.255`, `192.168.30.0 0.0.0.255` | `passive-interface Vlan30`, `log-adjacency-changes` |
| `Dist-Switch-2` | `ospf 1`, ID `3.3.3.3` | `10.0.1.0 0.0.0.3`, `192.168.10.0 0.0.0.255`, `192.168.20.0 0.0.0.255`, `192.168.30.0 0.0.0.255` | `passive-interface Vlan30`, `log-adjacency-changes`; `FULL/BDR` seen with `2.2.2.2` on `Vlan10` and `Vlan20` |

## Configuration
```cisco
configure terminal
! Example OSPF configuration on Dist-Switch-2
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes
 passive-interface Vlan30
 network 10.0.1.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
end
```

```cisco
configure terminal
! Example OSPF configuration on Edge-Router
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.1.0 0.0.0.3 area 0
end
```

## Verification
```cisco
show ip ospf neighbor
show ip protocols
show ip route ospf
```
Expected output: `show ip ospf neighbor` lists adjacencies in `FULL` / `FULL/DR` / `FULL/BDR` state; `show ip protocols` displays the active OSPF process, Router ID, Area `0` networks, and `Passive Interface(s): Vlan30`.

## Issues Encountered & Resolution
- **Overbroad Wildcard Mask on `Dist-Switch-2`**: An extra `network 10.0.1.0 0.0.0.255 area 0` entry was removed with `no network 10.0.1.0 0.0.0.255 area 0`, leaving `10.0.1.0 0.0.0.3 area 0` to match the `/30` point-to-point link cleanly.
- **OSPF Adjacency / Interface Verification on `Gi0/1`**: Verified physical cabling (`show cdp neighbors`) and interface status (`up/up` on `10.0.1.1/30` and `10.0.1.2/30`), noting that Cisco IOS 12.2(37)SE1 uses `network` statements under `router ospf 1` rather than interface-level `ip ospf area`.

## Exam Key Takeaways
- OSPF has a default administrative distance of **110** and uses **Area 0** (backbone area) as the core OSPF area.
- `passive-interface` stops OSPF `Hello` packets on that interface so neighbor relationships do not form there.

## Self-Check Questions
- Why was `no network 10.0.1.0 0.0.0.255 area 0` removed on `Dist-Switch-2`?
- What effect does `passive-interface Vlan30` have on OSPF operation?
- What is the default administrative distance of OSPF routes in Cisco IOS?

## Tricks & Quick Recall
- **OSPF Trick**: Link-state *live map/GPS* — routers exchange LSAs and build the shortest path tree (SPF) rather than blindly counting hops.
- **Adjacency Checklist**: Neighbors only form FULL state if **Area ID**, **Hello/Dead timers**, **subnet mask/network type**, and **authentication** match.
- **Verify**: show ip ospf neighbor, show ip route ospf, show ip protocols.
