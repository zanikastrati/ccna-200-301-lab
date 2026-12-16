# Lab 12 — Network Verification & Troubleshooting Workflow

## Problem Solved (Plain Analogy)
Think of a structured diagnostic checklist instead of guessing: first check if the cable and interface are up, then check neighbors and Layer 2/Layer 3 state, and finally save the working configuration. A disciplined verification workflow isolates whether an issue sits at Layer 1/2 (cables, port states, STP roles) or Layer 3/policy (IPs, routing, ACLs).

## Theory
- **Bottom-Up & Layer-by-Layer Verification**: Confirm physical/interface status (`up/up`) and neighbor discovery (`show cdp neighbors`) before checking higher-layer protocols such as STP (`show spanning-tree`), HSRP (`show standby brief`), OSPF (`show ip ospf neighbor`), or ACLs (`show access-lists`).
- **IOS Command Syntax Differences Across Versions/Platforms**: Available commands and submodes can vary by IOS release and device role (for example, routers vs multilayer switches, or `router ospf` configuration vs interface-level commands).
- **Saving Configuration (`write memory`)**: Commits active running changes to startup configuration so they persist across reloads.

## Why We Do It This Way
- Checking `show ip interface brief` and `show cdp neighbors` quickly confirms interface state (`up/up`) and direct physical cabling between devices such as `Dist-Switch-2` (`Gi0/1`) and `Edge-Router` (`Gi0/1`).
- Pairing protocol checks (`show spanning-tree vlan 10`, `show standby brief`, `show ip ospf neighbor`, `show access-lists`) with `write memory` keeps lab state verified and saved.

## Topology
| Device | Key Verification Commands Used | Observed Baseline Checkpoints |
| :--- | :--- | :--- |
| `Dist-Switch-2` | `show ip interface brief`, `show cdp neighbors`, `show spanning-tree vlan 10`, `show ip ospf neighbor`, `write memory` | `Gi0/1` (`10.0.1.1/30`) `up/up` to `Edge-Router Gi0/1`; `Gi0/2` `Root FWD` (cost `4`), `Po1` `Altn BLK` (cost `12`) in VLAN 10 |
| `Edge-Router` | `show ip interface brief`, `show cdp neighbors`, `show ip ospf neighbor`, `show ip ospf interface GigabitEthernet0/1`, `write memory` | `Gi0/0` (`10.0.0.2/30`), `Gi0/1` (`10.0.1.2/30`), `Gi0/2` (`8.8.8.1/24`) `up/up`; `No spanning tree instance exists` on router |

## Configuration
```cisco
! Typical verification and save sequence after configuration changes
show ip interface brief
show cdp neighbors
show spanning-tree vlan 10
show standby brief
show ip ospf neighbor
show access-lists
write memory
```

## Verification
```cisco
show ip interface brief
show cdp neighbors
write memory
```
Expected output: Interfaces show expected `up/up` status, `show cdp neighbors` confirms directly attached ports, and `write memory` outputs `[OK]`.

## Issues Encountered & Resolution
- **Blocked Port vs Broken Link (`Po1` `Altn BLK`)**: `Po1` showing no forwarding VLANs on one side was confirmed via `show spanning-tree vlan 10` to be an `Altn BLK` port (cost `12`) rather than a failed channel, while `Gi0/2` (`Root FWD`, cost `4`) carried traffic toward the root bridge.
- **OSPF & CLI Syntax Checks**: Verified `Gi0/1` cabling via `show cdp neighbors` and OSPF state via `show ip ospf neighbor` / `show ip ospf interface GigabitEthernet0/1`, confirming IOS 12.2(37)SE1 OSPF `network` configuration under `router ospf 1`.

## Exam Key Takeaways
- Routers do not run per-VLAN STP instances (`No spanning tree instance exists` for `show spanning-tree vlan 10` on a router).
- Always confirm interface status (`up/up`), neighbor adjacency/state, and `write memory` after troubleshooting changes.

## Self-Check Questions
- Why did `show spanning-tree vlan 10` return `No spanning tree instance exists` on `Edge-Router`?
- How do `show ip interface brief` and `show cdp neighbors` help separate a down/mismatched link from a routing or protocol issue?
- Why is `write memory` important after completing configuration and troubleshooting steps?

## Tricks & Quick Recall
- **Bottom-Up Troubleshooting**: Start at Layer 1/2 (interface up/up, cable, VLAN/trunk, STP/LACP) before blaming Layer 3 (IP, OSPF), NAT, DNS, or ACLs.
- **Prove with Real Traffic**: Never trust config text alone — test end-to-end with ping, 	raceroute, 
slookup, and show counters (hits / 	ranslations).
- **Verify**: show ip interface brief, show cdp neighbors, ping <ip>, 	raceroute <ip>.
