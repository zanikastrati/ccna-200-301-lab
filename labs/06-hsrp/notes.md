# Lab 07 — First Hop Redundancy Protocols (HSRP)

## Problem Solved (Plain Analogy)
Think of an office where all computers use one fixed exit door address (`VIP`) to reach other subnets and the internet. If the main gateway switch goes down, HSRP lets the standby switch take over that same virtual gateway automatically so hosts do not lose connectivity or need IP reconfiguration.

## Theory
- **HSRP (Hot Standby Router Protocol)**: A Cisco-proprietary First Hop Redundancy Protocol (FHRP) that groups two or more Layer 3 devices to present a single **Virtual IP (VIP)** and **Virtual MAC** (`0000.0c07.acxx` for HSRPv1, where `xx` is the hex group number) as the default gateway for end hosts.
- **Active vs Standby**: The device with the highest HSRP priority (default `100`; highest IP breaks ties) becomes `Active` and forwards packets sent to the VIP; the backup device stays in `Standby` and monitors HSRP `Hello` packets.
- **Preemption (`preempt`)**: Allows a higher-priority device (such as `Dist-Switch-1` at priority `110`) to reclaim the `Active` role after recovering from a failure or maintenance window.

## Why We Do It This Way
- Assigning priority `110` (`preempt`) on `Dist-Switch-1` and `100` (`preempt`) on `Dist-Switch-2` across VLANs `10`, `20`, and `30` aligns the active Layer 3 gateway with the primary distribution switch while keeping `Dist-Switch-2` ready for automatic failover.
- Keeping a single consistent VIP per VLAN (`192.168.10.1`, `192.168.20.1`, `192.168.30.1`) gives hosts in `STAFF`, `IT`, and `GUEST` a reliable default gateway.

## Topology
| Interface / VLAN | HSRP Group | Virtual IP (VIP) | `Dist-Switch-1` (`pri 110 P`) | `Dist-Switch-2` (`pri 100 P`) |
| :--- | :--- | :--- | :--- | :--- |
| `Vlan10` (`STAFF`) | `10` | `192.168.10.1` | `Active` (`local`, peer `192.168.10.3`) | `Standby` (`local`, active `192.168.10.2`) |
| `Vlan20` (`IT`) | `20` | `192.168.20.1` | `Active` (`local`, peer `192.168.20.3`) | `Standby` (`local`, active `192.168.20.2`) |
| `Vlan30` (`GUEST`) | `30` | `192.168.30.1` | `Active` (`local`, peer `192.168.30.3`) | `Standby` (`local`, active `192.168.30.2`) |

## Configuration
```cisco
configure terminal
! Example HSRP configuration on Dist-Switch-1 (Active, priority 110)
interface Vlan10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
exit
! Example HSRP configuration on Dist-Switch-2 (Standby, priority 100)
interface Vlan10
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
end
```

## Verification
```cisco
show standby brief
```
Expected output: `Dist-Switch-1` shows `Active` (`110 P`, `local`) for groups `10`, `20`, and `30` with VIPs `192.168.10.1`, `192.168.20.1`, and `192.168.30.1`; `Dist-Switch-2` shows `Standby` (`100 P`, `local`) for the same groups and VIPs.

## Issues Encountered & Resolution
- **HSRP Split-Brain / Interference**: When ACL filtering or link/control-plane issues interfere with HSRP communication or interface reachability, verify `show standby brief` and interface/ACL placement so only one device acts as `Active` per group.

## Exam Key Takeaways
- Hosts configure the HSRP **Virtual IP** as their default gateway, not the physical/SVI IP of either switch.
- `preempt` is required if a higher-priority router/switch should take back `Active` status automatically after coming back online.

## Self-Check Questions
- Why do client devices in VLAN 10 use `192.168.10.1` instead of `192.168.10.2` or `192.168.10.3` as their default gateway?
- What happens if `preempt` is disabled on `Dist-Switch-1` (`priority 110`) after `Dist-Switch-2` (`priority 100`) becomes `Active`?
- Which interfaces and groups are verified in `show standby brief` across `Dist-Switch-1` and `Dist-Switch-2`?

## Tricks & Quick Recall
- **HSRP VIP Trick**: End hosts point their **Default Gateway** to the **Virtual IP (VIP)** (e.g. .1), never to a single physical/SVI IP — if the Active router drops, Standby takes over seamlessly.
- **Priority & preempt Trick**: Higher priority (default 100) wins Active; add standby <grp> preempt so the preferred primary router reclaims Active after coming back online.
- **Verify**: show standby brief.
