# Lab 04 — STP / Rapid PVST+ (RSTP)

## Problem Solved (Plain Analogy)
Think of a ring road around a city centre. A ring is great for resilience: if one road is closed, traffic goes the other way round. But Ethernet frames have no hop limit, so a broadcast on a switched ring is copied from switch to switch forever (a **broadcast storm**), MAC tables keep flipping between ports (**MAC flapping**) and hosts receive duplicate frames.

Spanning Tree is the traffic authority. Every road stays built, but it barricades exactly the roads that would close a circle, and it opens a barricaded road the moment another one fails.

## Theory

### The STP family
| Protocol | Standard | Per VLAN | Typical convergence |
| :--- | :--- | :--- | :--- |
| STP | 802.1D | No (one tree) | 30–50 s (20 s max age + 2 × 15 s forward delay) |
| PVST+ | Cisco, based on 802.1D | Yes | 30–50 s |
| RSTP | 802.1w | No | a few seconds or less |
| Rapid PVST+ | Cisco, based on 802.1w | Yes | a few seconds or less |

On Catalyst switches the default mode is PVST+. This lab uses `spanning-tree mode rapid-pvst`.

### Bridge ID
Bridge ID = priority (multiples of 4096) + system ID extension (the VLAN number) + MAC address. The default priority is 32768. The **lowest Bridge ID wins** the root election. Example from this lab: priority 24576 in VLAN 10 is shown as 24586.

### Elections and port roles
1. All switches elect one **Root Bridge** (lowest Bridge ID).
2. Every non-root switch picks one **Root Port**: the port with the lowest cost to the root (ties: lowest sender Bridge ID, then lowest sender port ID).
3. Every segment gets one **Designated Port**: the port with the lowest cost to the root.
4. Every remaining port is **Alternate** (a backup path to the root, discarding) or **Backup** (a redundant port on the same segment).

### Port states
RSTP has three states: **Discarding** (shown as `BLK`), **Learning** and **Forwarding** (`FWD`). Old 802.1D had five (blocking, listening, learning, forwarding, disabled).

### Path cost (short method, as seen in this lab)
| Link speed | Cost |
| :--- | :--- |
| 10 Mbps | 100 |
| 100 Mbps (Fa) | 19 |
| 1 Gbps (Gi) | 4 |
| 10 Gbps | 2 |
| 2 × 100 Mbps EtherChannel | 12 (observed in this lab) |

### Protection features
| Feature | What it does |
| :--- | :--- |
| PortFast | Edge port goes to forwarding immediately |
| BPDU Guard | Port goes `err-disabled` if a BPDU arrives (rogue switch) |
| Root Guard | Stops a port from accepting a better root |
| Loop Guard | Stops a port from becoming designated when BPDUs disappear |

## Why We Do It This Way
- **Why set the root manually?** With default priorities (32768 everywhere) the lowest MAC wins by luck, and it could be a cheap access switch. Here Dist-Switch-1 has priority 24576 (primary root) and Dist-Switch-2 has 28672 (secondary root) for VLANs 1, 10, 20 and 30. Priorities must be multiples of 4096.
- **Why should the root be the HSRP Active router?** Dist-Switch-1 is both the root and the HSRP Active router (priority 110, preempt) for VLANs 10, 20 and 30. Traffic from hosts to the default gateway then follows the shortest tree path without extra hops.
- **Why PortFast and BPDU Guard on host ports?** A PC does not need to wait for STP, so PortFast puts the port in forwarding at once. BPDU Guard protects it: if someone plugs in a switch, the port goes `err-disabled` instead of changing the topology. Recovery: `shutdown`, then `no shutdown`.
- **Why `portfast trunk` on Dist-Switch-1 Fa0/10?** The WLC is an end device on a trunk link, not a switch.

## Topology
![Lab topology](../../topology/topology.png)

Layer 2 links of the HQ (from `show cdp neighbors`):

| Link | Side A | Side B | Type |
| :--- | :--- | :--- | :--- |
| 1 | Dist-Switch-1 Po1 (Fa0/1-2) | Dist-Switch-2 Po1 (Fa0/1-2) | EtherChannel trunk |
| 2 | Dist-Switch-1 Po2 (Fa0/21-22) | Access-Switch-2 Po2 (Fa0/21-22) | EtherChannel trunk |
| 3 | Dist-Switch-1 Gi0/2 | Access-Switch-1 Gi0/1 | trunk |
| 4 | Dist-Switch-2 Gi0/2 | Access-Switch-1 Gi0/2 | trunk |

The Edge-Router links to Gi0/1 on both distribution switches are routed ports (`no switchport`), so they are not part of the spanning tree. Links 1, 3 and 4 form the Layer 2 triangle that STP has to break. Access-Switch-2 has a single uplink (Po2), so it cannot create a loop.

Observed port roles:

| Switch | Port | Role | State | Cost | Connected to |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Dist-Switch-1 (root) | Gi0/2 | Designated | FWD | 4 | Access-Switch-1 Gi0/1 |
| Dist-Switch-1 | Po1 | Designated | FWD | 12 | Dist-Switch-2 Po1 |
| Dist-Switch-1 | Po2 | Designated | FWD | 12 | Access-Switch-2 Po2 |
| Dist-Switch-1 | Fa0/10 | Designated | FWD | 19 | WLC-HQ-01 |
| Dist-Switch-2 | Gi0/2 | Root | FWD | 4 | Access-Switch-1 Gi0/2 |
| Dist-Switch-2 | Po1 | Alternate | BLK | 12 | Dist-Switch-1 Po1 |
| Access-Switch-1 | Gi0/1 | Root | FWD | 4 | Dist-Switch-1 Gi0/2 |
| Access-Switch-1 | Gi0/2 | Designated | FWD | 4 | Dist-Switch-2 Gi0/2 |
| Access-Switch-1 | Fa0/6 | Designated | FWD | 19 | AP-FL1-01 |
| Access-Switch-2 | Po2 | Root | FWD | 12 | Dist-Switch-1 Po2 |

Dist-Switch-1 and Dist-Switch-2 rows are from VLAN 10. Access switch rows are from VLAN 1 (all VLANs share the same root). Root path cost: Dist-Switch-1 = 0, Access-Switch-1 = 4, Dist-Switch-2 = 8, Access-Switch-2 = 12.

## Configuration
Dist-Switch-1 (root):
~~~cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 1,10,20,30 priority 24576
interface FastEthernet0/10
 spanning-tree portfast trunk
~~~

Dist-Switch-2 (secondary root):
~~~cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 1,10,20,30 priority 28672
~~~

Access-Switch-1 (the same two lines are on Fa0/1, Fa0/2, Fa0/3 and Fa0/10):
~~~cisco
spanning-tree mode rapid-pvst
spanning-tree extend system-id
interface FastEthernet0/1
 spanning-tree portfast
 spanning-tree bpduguard enable
~~~

Access-Switch-2 (Fa0/1 and Fa0/2 have PortFast and BPDU Guard; changed from classic PVST+ to Rapid PVST+ in Experiment 1):
~~~cisco
spanning-tree mode rapid-pvst
spanning-tree extend system-id
~~~

## Verification
~~~cisco
show spanning-tree
show spanning-tree vlan 10
show interfaces trunk
~~~

Dist-Switch-1, VLAN 10 section of `show spanning-tree`:
~~~
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    24586
             Address     00E0.8F68.4096
             This bridge is the root
  Bridge ID  Priority    24586  (priority 24576 sys-id-ext 10)
             Address     00E0.8F68.4096

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/10           Desg FWD 19        128.10   P2p
Gi0/2            Desg FWD 4         128.26   P2p
Po1              Desg FWD 12        128.27   P2p
Po2              Desg FWD 12        128.28   P2p
~~~

Dist-Switch-2, VLAN 10 section:
~~~
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    24586
             Address     00E0.8F68.4096
             Cost        8
             Port        26(GigabitEthernet0/2)
  Bridge ID  Priority    28682  (priority 28672 sys-id-ext 10)
             Address     00E0.F7A7.DB48

Interface        Role Sts Cost      Prio.Nbr Type
Gi0/2            Root FWD 4         128.26   P2p
Po1              Altn BLK 12        128.27   P2p
~~~

Access-Switch-1, VLAN 1 section:
~~~
  Root ID    Priority    24577
             Address     00E0.8F68.4096
             Cost        4
             Port        25(GigabitEthernet0/1)
  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/6            Desg FWD 19        128.6    P2p
Gi0/2            Desg FWD 4         128.26   P2p
Gi0/1            Root FWD 4         128.25   P2p
~~~

### How to read it
1. **Root ID vs Bridge ID.** Root ID is the switch the local switch believes is root. Bridge ID is the local switch itself. If they match and it says `This bridge is the root`, you are on the root.
2. **Cost and Port** (only on non-root switches) show the root path cost and the root port.
3. **Interface table:** `Role` (Root, Desg, Altn), `Sts` (FWD or BLK), `Cost` of the port.
4. Priority 24586 = 24576 + VLAN 10.

## Findings
1. **Dist-Switch-1 is the root for VLANs 1, 10, 20 and 30** and also the HSRP Active router for 10, 20 and 30. Root and gateway are aligned.
2. **Dist-Switch-2 reaches the root through Access-Switch-1, not through Po1.** Via Gi0/2 the cost is 4 + 4 = 8. Via Po1 it is 12. So Po1 is Alternate and blocking on Dist-Switch-2, and `show interfaces trunk` there shows `Po1 none` in the forwarding list. The direct inter-distribution link carries no VLAN traffic, and HSRP hellos travel through the access switch.
3. **Access-Switch-1 has two uplinks to two different switches.** It has no blocked port: its Gi0/2 is Designated, because its root cost (4) is lower than Dist-Switch-2's (12) on that segment. The blocked port ended up on Dist-Switch-2.
4. **Access-Switch-2 has a single uplink**, so every port forwards and Po2 is its Root Port.
5. **Access-Switch-2 ran classic PVST+** (`protocol ieee`) until Experiment 1 below, the only HQ switch not on Rapid PVST+. It now runs Rapid PVST+ (`protocol rstp`) like the other HQ switches.
6. **The Edge-Router links are routed**, so STP ignores them.

## Branch Comparison (BR-DSW1 and BR-DSW2)
BR-DSW2, VLAN 10 section:
~~~
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0001.641C.C796
             This bridge is the root
  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
~~~

BR-DSW1, VLAN 10 section:
~~~
  Root ID    Priority    32778
             Address     0001.641C.C796
             Cost        4
             Port        26(GigabitEthernet0/2)

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/3            Desg FWD 19        128.3    P2p
Fa0/5            Desg FWD 19        128.5    P2p
Gi0/2            Root FWD 4         128.26   P2p
~~~

- Both switches run `ieee`, which is classic PVST+.
- All priorities are default (32768). BR-DSW2 is the root of all VLANs (1, 10, 20, 30, 40, 50, 99 and 254) only because its MAC (0001.641C.C796) is lower than BR-DSW1's (000A.41BA.8730). Nobody chose it.
- The branch design uses BR-DSW1 as HSRP Active (see the design README), so here root and gateway are on different switches, the opposite of the HQ.
- BR-DSW1 has two parallel links to BR-DSW2: Gi0/2 (root port, cost 4) and Fa0/2 to Fa0/3 (alternate, blocking, cost 19). They are not bundled because they have different speeds. See [Lab 05](../05-etherchannel-lacp/).

## Experiments (verified in Packet Tracer)

### Experiment 1: Access-Switch-2 to Rapid PVST+
Access-Switch-2 was the only HQ switch still on classic PVST+. Change:
~~~cisco
spanning-tree mode rapid-pvst
~~~
`show spanning-tree vlan 10` before the change:
~~~
  Spanning tree enabled protocol ieee
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Po2              Root FWD 12        128.27   P2p
~~~
Immediately after the change:
~~~
  Spanning tree enabled protocol rstp
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg BLK 19        128.1    P2p
Po2              Root LIS 12        128.27   P2p
~~~
- The protocol line changed from `ieee` to `rstp`. Roles and costs stayed the same (Po2 is still the Root Port, cost 12).
- The output was captured during the transition. Packet Tracer briefly shows `BLK` and `LIS` (listening) while ports re-converge. Real RSTP has no listening state, so this is simulator behaviour.
- Connectivity afterwards: `ping 192.168.10.1` from PC-HR, 4 of 4 replies.
- The change was saved with `write memory`.

### Experiment 2A: shut down Gi0/2 on Dist-Switch-2
~~~cisco
interface GigabitEthernet0/2
 shutdown
~~~
`show spanning-tree vlan 10` on Dist-Switch-2:

| Moment | Gi0/2 | Po1 | Root path cost |
| :--- | :--- | :--- | :--- |
| Before | Root FWD, cost 4 | Altn BLK, cost 12 | 8 |
| After `shutdown` | down | Root FWD, cost 12 | 12 |
| After `no shutdown` | Root FWD, cost 4 | Altn BLK, cost 12 | 8 |

- Po1 was the Alternate Port, so it became Root Port at once. RSTP lets an Alternate Port take over without waiting for timers.
- With Gi0/2 down, `show interfaces trunk` on Dist-Switch-2 lists Po1 with VLANs 1,10,20,30 in forwarding state. Before, it listed none.
- When the link came back, the old roles returned: the Gigabit path (cost 8) is cheaper than the FastEthernet bundle (cost 12).
- This test shows the role change but no user impact, because user traffic does not use this link.

### Experiment 2B: shut down Gi0/2 on Dist-Switch-1 during a continuous ping
Setup: `ping -t 192.168.10.1` (the HSRP gateway) from a PC on Access-Switch-1 in VLAN 10, then on Dist-Switch-1:
~~~cisco
interface GigabitEthernet0/2
 shutdown
~~~
This takes down the link Dist-Switch-1 Gi0/2 to Access-Switch-1 Gi0/1, which is the Root Port of Access-Switch-1.

`show spanning-tree vlan 10` on Dist-Switch-2 during the failure:
~~~
  Root ID    Priority    24586
             Address     00E0.8F68.4096
             Cost        12
             Port        27(Port-channel1)

Interface        Role Sts Cost      Prio.Nbr Type
Po1              Root FWD 12        128.27   P2p
Gi0/2            Desg FWD 4         128.26   P2p
~~~
Ping result: 3 replies, 5 consecutive timeouts, then replies resumed.

- Dist-Switch-2 now reaches the root over Po1 (cost 12), and its Gi0/2 became Designated toward Access-Switch-1. Access-Switch-1 therefore reaches the gateway through Dist-Switch-2 and Po1. (The Access-Switch-1 output was not captured; its path follows from the Designated Gi0/2 on Dist-Switch-2.)
- Failover works, but users lose connectivity for a moment. The number of lost pings depends on Packet Tracer timing and is not a measure of real hardware convergence time.
- This is the case where the blocked Po1 matters: it is the backup path that carries traffic when the primary uplink fails.

## Open Items (not applied in this lab)

**Prefer the direct link.** On Dist-Switch-2:
~~~cisco
interface GigabitEthernet0/2
 spanning-tree cost 20
~~~
Expected: the path via Gi0/2 costs 24 and Po1 costs 12, so Po1 becomes Root FWD and Gi0/2 becomes Alternate (blocking). Undo with `no spanning-tree cost`.

**Align the branch (root with HSRP Active).** On BR-DSW1 and BR-DSW2:
~~~cisco
spanning-tree mode rapid-pvst
~~~
On BR-DSW1:
~~~cisco
spanning-tree vlan 1,10,20,30,40,50,99,254 priority 24576
~~~
On BR-DSW2:
~~~cisco
spanning-tree vlan 1,10,20,30,40,50,99,254 priority 28672
~~~

## Exam Key Takeaways
- Lowest Bridge ID wins the root election. Priority is a multiple of 4096, and the VLAN number is added to it.
- Root Port is chosen by lowest path cost. Cost: 10 Mbps = 100, 100 Mbps = 19, 1 Gbps = 4, 10 Gbps = 2.
- Roles: Root, Designated, Alternate, Backup. RSTP states: Discarding, Learning, Forwarding.
- PVST+ is the Cisco default. Rapid PVST+ is enabled with `spanning-tree mode rapid-pvst`.
- PortFast goes on edge ports, BPDU Guard protects them. An `err-disabled` port is recovered with `shutdown` and `no shutdown`.
- STP treats an EtherChannel as one link.

## Self-Check Questions
1. Which switch is the root for VLAN 10, and how do you know? *(Dist-Switch-1: `This bridge is the root`, priority 24586.)*
2. Why does the priority show 24586 and not 24576? *(The VLAN number, 10, is added as system ID extension.)*
3. Why is Po1 blocked on Dist-Switch-2 although it is a direct link? *(The path through Access-Switch-1 costs 4 + 4 = 8, the Po1 path costs 12.)*
4. Why does Access-Switch-1 have no blocked port? *(On the segment to Dist-Switch-2 its root cost, 4, is lower than Dist-Switch-2's, so its port is Designated.)*
5. What happens on a PortFast port with BPDU Guard when a switch is plugged in? *(It goes `err-disabled`.)*
6. Which values are valid bridge priorities? *(Multiples of 4096, 0 to 61440.)*

## Tricks and Quick Recall
- STP is loop traffic control: redundant cables stay plugged in, one path is blocked.
- Root Port = the best way **to** the root. Designated Port = the best way **from** a segment to the root. Everything else = Alternate.
- Verify with `show spanning-tree vlan <id>`: start from the line `This bridge is the root`.