# Lab 11 — Wireless LAN Foundations (WLC & AP Trunking)

## Problem Solved (Plain Analogy)
Think of wired floor cables carrying labeled department mail to wireless access points and a central controller so wireless clients can join the right VLANs cleanly. In enterprise campus designs, switch trunk ports carry multiple VLANs between switches, access points (`AP-FL1-01`), and the wireless LAN controller (`WLC-HQ-01`).

## Theory
- **Switch-to-AP and Switch-to-WLC Trunks**: Trunk links (`802.1Q`) carry tagged frames for configured VLANs (such as `10,20,30`) along with untagged frames on the **Native VLAN** (observed as VLAN `20` on the WLC and AP trunk links in this topology).
- **PortFast on Trunk Links (`spanning-tree portfast trunk`)**: Moves a trunk port connected to an end device/controller (`WLC-HQ-01` on `Dist-Switch-1 Fa0/10`) immediately to the forwarding state without waiting for standard STP convergence delays, provided no switching loop is attached.
- **VLAN Consistency**: Both ends of a trunk must agree on allowed VLANs and native VLAN settings to avoid unexpected VLAN mapping or dropped frames.

## Why We Do It This Way
- Allowing VLANs `10,20,30` on `Dist-Switch-1 Fa0/10` (`Link_to_WLC-HQ-01`) and `Access-Switch-1 Fa0/6` (`Link_to_AP-FL1-01`) enables wireless/controller traffic across the campus VLANs.
- Applying `spanning-tree portfast trunk` on `Dist-Switch-1 Fa0/10` speeds up link readiness toward `WLC-HQ-01`.

## Topology
| Switch | Interface | Connected Target | Observed Trunk / STP Settings |
| :--- | :--- | :--- | :--- |
| `Dist-Switch-1` | `Fa0/10` | `WLC-HQ-01` | 802.1Q trunk, Native VLAN `20`, allowed `10,20,30`, `portfast trunk` |
| `Access-Switch-1` | `Fa0/6` | `AP-FL1-01` | Trunk, Native VLAN `20`, allowed `10,20,30` |

## Configuration
```cisco
configure terminal
! Example trunk toward WLC-HQ-01 on Dist-Switch-1
interface FastEthernet0/10
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 20
 switchport trunk allowed vlan 10,20,30
 spanning-tree portfast trunk
end
```

## Verification
```cisco
show interfaces trunk
show spanning-tree interface FastEthernet0/10
show cdp neighbors
```
Expected output: `show interfaces trunk` shows `Fa0/10` (on `Dist-Switch-1`) and `Fa0/6` (on `Access-Switch-1`) trunking with native VLAN `20` and allowed VLANs `10,20,30`.

## Issues Encountered & Resolution
- **Native VLAN Awareness**: Verify that the native VLAN configured on WLC/AP trunk ports (`20` in the observed lab links) matches across connected trunk sides to prevent untagged frame misplacement.

## Exam Key Takeaways
- Trunk links carrying VLANs `10,20,30` transport multiple VLANs over a single physical connection.
- `spanning-tree portfast trunk` should only be used on trunk ports connected to non-loop-forming devices such as a WLC or server/host trunk.

## Self-Check Questions
- Which interfaces connect toward `WLC-HQ-01` and `AP-FL1-01` in this topology, and which VLANs are allowed on them?
- Why is `spanning-tree portfast trunk` used on `Dist-Switch-1 Fa0/10`?
- What should be checked first if native VLANs differ across a trunk link?

## Tricks & Quick Recall
- **WLC + AP Trunking Trick**: The switch port leading to a WLC/AP must carry the required VLANs cleanly (802.1Q trunk / matching native & allowed VLANs) so management and client WLAN VLANs reach their destinations.
- **Control vs. Data Plane**: The **WLC** centralizes wireless management/policies while **APs** handle radio coverage (RF) and client associations.
- **Verify**: show interfaces trunk, show cdp neighbors, show wlan summary (on WLC).
