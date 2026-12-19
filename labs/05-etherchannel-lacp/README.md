# Lab 05 — EtherChannel (LACP)

## Problem Solved (Plain Analogy)
Imagine two lanes between two cities. If the traffic authority (STP) sees two parallel roads between the same two points, it treats them as a loop and closes one, so half the capacity is wasted. EtherChannel merges the lanes into one wide road. STP sees one road, nothing is closed, and if one lane breaks the road stays open with less capacity.

## Theory

### Terms
- **EtherChannel** bundles several physical links into one logical link.
- **Port-channel** (`Po1`, `Po2`) is the logical interface. The physical links are its members.
- STP, trunking and VLAN settings apply to the Port-channel as a single link.

### Negotiation protocols
| Protocol | Standard | Modes |
| :--- | :--- | :--- |
| LACP | IEEE 802.3ad | `active`, `passive` |
| PAgP | Cisco | `desirable`, `auto` |
| Static | none | `on` |

| Side A | Side B | Result |
| :--- | :--- | :--- |
| active | active | bundle |
| active | passive | bundle |
| passive | passive | no bundle |
| desirable | desirable or auto | bundle (PAgP) |
| auto | auto | no bundle |
| on | on | bundle (no negotiation) |
| on | active, passive, desirable or auto | no bundle |

### Rules
- All members need the same speed, duplex, trunk or access mode, allowed VLANs and native VLAN.
- Up to 8 active links per bundle (LACP also supports standby links).
- Load balancing is done with a hash of addresses, so one flow always uses one member. Two 100 Mbps links do not make a single file transfer 200 Mbps.
- A bundle cannot span two independent switches (that needs stacking or a multi-chassis technology).

### Status flags in `show etherchannel summary`
| Flag | Meaning |
| :--- | :--- |
| SU | Port-channel is Layer 2 and in use (healthy) |
| P | member is bundled in the port-channel |
| I | member is stand-alone (not bundled) |
| s | member is suspended (typically a configuration mismatch) |
| D | down |

## Why We Do It This Way
- **Why bundle Dist-Switch-1 and Dist-Switch-2 (Po1)?** It is the backbone between the two distribution switches. Two links give more capacity and survive a single failure, and STP counts them as one link.
- **Why bundle the uplink to Access-Switch-2 (Po2)?** Same reasons. Po2 only allows VLANs 10 and 20 because Access-Switch-2 only serves those VLANs, which keeps unneeded VLANs and flooding off the link.
- **Why `mode active` on both sides?** LACP checks both sides before bundling, so a mismatch is detected instead of silently creating a loop. A static `on` bundle forms blindly.
- **Why is the trunk configured on the Port-channel?** The members inherit it. The trunk settings must be identical on every member and on the Port-channel.

## Topology
![Lab topology](../../topology/topology.png)

| Port-channel | Switch A | Members | Switch B | Members | Protocol | Allowed VLANs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Po1 | Dist-Switch-1 | Fa0/1, Fa0/2 | Dist-Switch-2 | Fa0/1, Fa0/2 | LACP active/active | 1-1005 (all) |
| Po2 | Dist-Switch-1 | Fa0/21, Fa0/22 | Access-Switch-2 | Fa0/21, Fa0/22 | LACP active/active | 10, 20 |

Access-Switch-1 has no EtherChannel: its two uplinks (Gi0/1 and Gi0/2) go to two different switches, so they cannot be bundled.

## Configuration
Dist-Switch-1:
~~~cisco
interface range FastEthernet0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface range FastEthernet0/21 - 22
 switchport trunk allowed vlan 10,20
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 2 mode active
interface Port-channel2
 switchport trunk allowed vlan 10,20
 switchport trunk encapsulation dot1q
 switchport mode trunk
~~~

Dist-Switch-2:
~~~cisco
interface range FastEthernet0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
~~~

Access-Switch-2 (the 2960 supports only 802.1Q, so there is no encapsulation command):
~~~cisco
interface range FastEthernet0/21 - 22
 switchport trunk allowed vlan 10,20
 switchport mode trunk
 channel-group 2 mode active
interface Port-channel2
 switchport trunk allowed vlan 10,20
 switchport mode trunk
~~~

## Verification
~~~cisco
show etherchannel summary
show interfaces trunk
show cdp neighbors
show spanning-tree
~~~

Dist-Switch-1:
~~~
Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P)
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
~~~

Dist-Switch-2 and Access-Switch-2 show `1  Po1(SU)  LACP  Fa0/1(P) Fa0/2(P)` and `2  Po2(SU)  LACP  Fa0/21(P) Fa0/22(P)` respectively. Access-Switch-1 shows `Number of channel-groups in use: 0`.

Dist-Switch-1 `show interfaces trunk` (the bundle is listed, not its members):
~~~
Port        Mode         Encapsulation  Status        Native vlan
Po1         on           802.1q         trunking      1
Po2         on           802.1q         trunking      1
Fa0/10      on           802.1q         trunking      20
Gig0/2      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Po1         1-1005
Po2         10,20
~~~

### How to read it
1. `Po1(SU)`: S = Layer 2, U = in use. This is the healthy state.
2. `Fa0/1(P)`: the member is bundled. `(I)` or `(s)` would point to a mismatch.
3. Both ends must show the same bundle. Compare `show etherchannel summary` on both sides.
4. `show cdp neighbors` lists each member port and also `Por 1` or `Por 2`.

## Findings
1. **Both bundles are healthy** (`SU`, members `P`, LACP active on both ends).
2. **STP sees one link.** A Port-channel of 2 × FastEthernet costs 12 (a single FastEthernet costs 19), so the two parallel links are never blocked against each other. Dist-Switch-2 still blocks Po1 as a whole, because the Gigabit path through Access-Switch-1 is cheaper. See [Lab 04](../04-stp-rstp/).
3. **Access-Switch-1 cannot use EtherChannel** for its two uplinks because they end on two different switches. STP manages them instead.
4. **Branch (BR-DSW1 and BR-DSW2): zero channel-groups.** There are two parallel links, Gi0/2 to Gi0/2 (1 Gbps) and Fa0/2 to Fa0/3 (100 Mbps). Members must have the same speed, so they cannot be bundled, and STP blocks the slower one (`Fa0/2 Altn BLK`).
5. **Simulator note:** in the VLAN 1 STP table Packet Tracer lists Fa0/21 and Fa0/22 beside Po2 and shows Po2 although it only allows VLANs 10 and 20. Real IOS would list only the port-channel. Treat this as simulator behaviour.

## Experiments (verified in Packet Tracer)

### Experiment: lose one member of Po2
Setup: `ping -t 192.168.10.1` (the HSRP gateway) from PC-HR, which sits on Access-Switch-2 in VLAN 10. Its traffic leaves through Po2 to Dist-Switch-1. Then on Dist-Switch-1:
~~~cisco
interface FastEthernet0/21
 shutdown
~~~
`show etherchannel summary` on Dist-Switch-1:

| Moment | Po1 | Po2 |
| :--- | :--- | :--- |
| Before | `Po1(SU)  Fa0/1(P) Fa0/2(P)` | `Po2(SU)  Fa0/21(P) Fa0/22(P)` |
| After `shutdown` | `Po1(SU)  Fa0/1(P) Fa0/2(P)` | `Po2(SU)  Fa0/21(D) Fa0/22(P)` |
| After `no shutdown` | `Po1(SU)  Fa0/1(P) Fa0/2(P)` | `Po2(SU)  Fa0/21(P) Fa0/22(P)` |

- The channel stays `SU` while one member is `D` (down). Always read the channel flag and the member flags separately.
- The bundle keeps working on one link, at half the capacity. Po1 is not affected.
- After `no shutdown`, the switch log shows the port up and the summary shows both members `(P)` again within about 2 seconds.
- Ping result: 109 sent, 103 received, 6 lost (6%). All 6 losses were consecutive, in a single block. The output does not show whether they happened when the port went down or when it came back. Packet Tracer timing does not measure real hardware convergence.

## Open Items (not applied in this lab)

**Bundle the branch uplinks** (not possible with the current Gi and Fa mix). It would need two links of the same speed between BR-DSW1 and BR-DSW2, with the same configuration on both ends:
~~~cisco
interface range GigabitEthernet0/2 , GigabitEthernet0/1
 channel-group 1 mode active
~~~
Use only free ports of the same speed.
## Exam Key Takeaways
- LACP is the open standard (802.3ad): `active` and `passive`. PAgP is Cisco: `desirable` and `auto`.
- Passive with passive and auto with auto never form a bundle. `on` only works with `on`.
- Members must match in speed, duplex, VLAN and trunk settings.
- STP treats the Port-channel as one link. Load balancing is per flow, not per packet.
- Check with `show etherchannel summary`: `SU` for the channel and `P` for the members.

## Self-Check Questions
1. What do `Po2(SU)` and `Fa0/21(P)` mean? *(The Layer 2 port-channel is in use, and the member is bundled.)*
2. Will a bundle form if one side is `passive` and the other `passive`? *(No, at least one side must be `active`.)*
3. Why can Access-Switch-1's two uplinks not be bundled? *(They go to two different switches.)*
4. Can two links of different speeds (Gi0/2 and Fa0/2 on the branch) be in one EtherChannel? *(No, members must have the same speed.)*
5. Why does STP not block one of the two Po2 links? *(STP sees Po2 as one logical link.)*
6. Does a 2 × 100 Mbps bundle give a single file transfer 200 Mbps? *(No, each flow stays on one member.)*

## Tricks and Quick Recall
- **Active + Active** is the safest LACP choice.
- Configure the same trunk settings on the Port-channel and on every member.
- `(I)` or `(s)` on a member: compare both ends line by line (speed, duplex, mode, allowed VLANs, native VLAN, channel-group mode).
- Verify: `show etherchannel summary`, `show interfaces trunk`, `show spanning-tree`.