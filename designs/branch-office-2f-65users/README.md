# Branch Office - 2 Floors, 65 Users (branch-office-2f-65users)

## 1. Purpose and Design Rationale
This lab models a two-floor branch office (Branch-2F) supporting 65 users for a CCNA 200-301 portfolio (ccna-200-301-lab).
- Segmentation (65 users across 2 floors): Separates user data (VLAN 10: 10.65.10.0/24 and 192.168.10.0/24 lab segment), management (VLAN 99: 10.65.99.0/24), and the router uplink shared by BR-RTR, BR-DSW1 and BR-DSW2 (VLAN 254: 10.65.254.0/24; OSPF transit links on 10.65.250.0/30, 10.0.1.0/30, and 172.16.19.0/30).
- Hierarchical topology: BR-RTR (ISR4321) and Edge-Router in OSPF Area 0, BR-DSW1 and BR-DSW2 (3560-24PS) Layer 3 distribution switches for inter-VLAN routing and HSRP redundancy, and BR-ASW1 and BR-ASW2 (2960-24TT) access switches.
- Troubleshooting and hardening: Covers enable password lockout recovery, cable/port mapping fixes, Native VLAN mismatch resolution (254 vs 1), HSRP/STP verification, OSPF Area 0 LSDB/RIB troubleshooting, return-path routing for VLAN 99/10, SSHv2, management VTY ACL, and access port security.

## 2. Topology, Devices, and Links
- Edge & Core Routers: BR-RTR (Cisco ISR4321, RID 10.255.255.1), Edge-Router (OSPF router-id 1.1.1.1)
- Distribution Switches: BR-DSW1 (Cisco 3560-24PS, RID 2.2.2.2), BR-DSW2 (Cisco 3560-24PS, RID 3.3.3.3)
- Access Switches: BR-ASW1 (Cisco 2960-24TT), BR-ASW2 (Cisco 2960-24TT)
- Endpoints: PC-F1-DATA (10.65.10.11), PC-F1-MGMT (10.65.99.11), PC-F2-DATA, PC-F2-MGMT (10.65.99.2 hop / VLAN 99), PC-STAFF (192.168.10.51/24, gateway 192.168.10.1)
- Router-to-Distribution Uplink: BR-RTR Gig0/0/0 <-> BR-DSW1 Gig0/1 (access in VLAN 254, 10.65.254.0/24); BR-RTR Serial0/1/0 (10.65.250.2) <-> upstream link (10.65.250.1)
- Distribution-to-Distribution Links: BR-DSW1 <-> BR-DSW2 (Gig0/2 <-> Gig0/2 and Fa0/2 <-> Fa0/3, plus Vlan254 OSPF adjacency)
- Distribution-to-Access Links: BR-DSW1 Fa0/3 <-> BR-ASW1 Gig0/1; BR-DSW1 Fa0/5 <-> BR-ASW2 Gig0/1; BR-DSW2 Fa0/4 / Fa0/5 <-> access switches per floor cabling
- Access-to-Endpoint Links: BR-ASW1 Fa0/1 (VLAN 10) -> PC-F1-DATA, Fa0/6 (VLAN 99) -> PC-F1-MGMT; BR-ASW2 Fa0/1 (VLAN 10) -> PC-F2-DATA, Fa0/6 (VLAN 99) -> PC-F2-MGMT

## 3. IP Addressing and VLAN Plan
- VLAN 10 (Data): 10.65.10.0/24 (255.255.255.0) | HSRP VIP: 10.65.10.1 | BR-DSW1 SVI: 10.65.10.2 | BR-DSW2 SVI: 10.65.10.3 | PC-F1-DATA: 10.65.10.11 (plus 192.168.10.0/24 staff segment with PC-STAFF at 192.168.10.51 and gateway 192.168.10.1)
- VLAN 99 (Management): 10.65.99.0/24 (255.255.255.0) | HSRP VIP: 10.65.99.1 | BR-DSW1 SVI: 10.65.99.2 | BR-DSW2 SVI: 10.65.99.3 | PC-F1-MGMT: 10.65.99.11
- VLAN 254 (Router Uplink and OSPF transit): 10.65.254.0/24 (255.255.255.0) | BR-RTR Gig0/0/0: 10.65.254.1 | BR-DSW1 Vlan254: 10.65.254.2 | BR-DSW2 Vlan254: 10.65.254.3. BR-RTR reports 10.65.254.1/24 (`show ip ospf interface`). BR-DSW1 and BR-DSW2 are fully adjacent with it, and OSPF requires matching masks on a broadcast segment, so they use /24 as well.

## 4. Redundancy, Spanning Tree, and Security Hardening
- HSRP (version 2): Group 10 (VIP 10.65.10.1) and Group 99 (VIP 10.65.99.1); BR-DSW1 Active (priority 110, preempt), BR-DSW2 Standby (priority 100, preempt).
- Spanning Tree (Rapid PVST+): BR-DSW1 is the Root Bridge (priority 24576) and the HSRP Active router; BR-DSW2 is the secondary root (priority 28672) for VLANs 1, 10, 20, 30, 40, 50, 99 and 254. BR-DSW2 forwards through Gi0/2 (Root FWD) and keeps Fa0/3 (the Fa0/2 to Fa0/3 link) in Altn BLK to prevent Layer 2 loops.
- OSPF (Area 0): Adjacencies verified across BR-RTR, BR-DSW1, BR-DSW2, and Edge-Router; Network LSA for 192.168.10.3 (/24) present in LSDB with attached routers 2.2.2.2 and 3.3.3.3.
- SSHv2 & VTY ACL: RSA 2048 keys generated, SSH enabled on BR-RTR, BR-DSW1, and BR-DSW2; MGMT-VTY-ACL on BR-DSW1/2 permits 10.65.99.0/24 and denies other sources on VTY.
- Port Security (BR-ASW1 & BR-ASW2): Enabled on active access ports Fa0/1 and Fa0/6 with maximum 2 MAC addresses, sticky learning, and restrict violation mode (trunk ports Gig0/1 and Gig0/2 excluded).

## 5. Root Cause and Resolution
- Enable password lockout on BR-RTR: Resolved after reboot password mismatch by resetting/reconfiguring BR-RTR, setting enable secret and local admin credentials, and reapplying static routes for 10.65.10.0/24 and 10.65.99.0/24 via 10.65.254.2.
- Uplink cabling and Native VLAN mismatch (0/5 ping): Fixed missing neighbor visibility on BR-RTR Gig0/0/0 and resolved %CDP-4-NATIVE_VLAN_MISMATCH (254 vs 1) by cabling BR-RTR Gig0/0/0 to BR-DSW1 Gig0/1, configuring Gig0/1 as access VLAN 254, bringing up Vlan254 (10.65.254.2; the segment mask is /24, see section 3), and setting default route 0.0.0.0/0 -> 10.65.254.1.
- OSPF RIB installation and PC-F2-MGMT -> PC-STAFF (192.168.10.51) path: Confirmed Network LSA 192.168.10.3 (/24) in Area 0 LSDB and route O 192.168.10.0/24 on BR-RTR via 10.65.250.1 (Serial0/1/0, metric 66); enabled ip routing on BR-DSW2 followed by OSPF process reset, verified PC-STAFF IP (192.168.10.51/24) and gateway (192.168.10.1) via local ping (0% loss), and isolated remaining hop-3 / return-path routing for 10.65.99.0/24.
- CLI syntax adjustments in IOS lab environment: Used interactive RSA key generation with 2048-bit modulus, standard username secret syntax, and standard ACL deny any without unsupported log keyword.

## 6. Verification
- BR-RTR -> 10.65.254.2: 100% (5/5)
- BR-RTR -> 10.65.10.11: 100% (5/5)
- BR-RTR -> 10.65.99.11: 100% (5/5)
- PC-F1-DATA -> 10.65.254.1: 0% loss (4/4)
- PC-F1-DATA -> 10.65.99.11: 0% loss (4/4)
- PC-STAFF (192.168.10.51) -> 192.168.10.1: 0% loss (4/4, TTL=255)
- PC-F2-MGMT -> 192.168.10.51: Tracert reaches 10.65.99.2 (hop 1) and 10.65.254.1 (hop 2), with hop-3 / return-path 10.65.99.0/24 routing identified for completion.
- HSRP & SSH/ACL/Port Security: Verified Active/Standby states, RSA 2048 SSHv2 enablement, VTY ACL application on BR-DSW1/2, and sticky port security on BR-ASW1/2 Fa0/1 and Fa0/6.

## 7. Update (Lab 24): Guest VLAN 40, DHCP, NAT and Routing Between Sites
This section adds the Lab 24 changes (see `labs/24-branch-network-segmentation/`) and leaves sections 1-6 unchanged.

Edge-Router is the HQ router and is not the same device as BR-RTR. It connects to Dist-Switch-1 over `10.0.0.0/30`, to Dist-Switch-2 over `10.0.1.0/30` and to BR-RTR over the serial link. The routing, NAT and ACL changes below were made on Edge-Router.

- **Why isolate the guest network (VLAN 40):** To separate guest traffic (`10.65.40.0/24`) from the internal networks (`10.65.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`) while still allowing internet access.
- **Why NAT overload on Gi0/2 and not on Gi0/1:** `GigabitEthernet0/2` holds `8.8.8.1`, so the overload was moved there and the wrong statement on `GigabitEthernet0/1` was removed.
- **Why `ip helper-address`:** To forward DHCP requests from the client VLANs to the centralized DHCP server in VLAN 50.
- **Why DHCP Snooping `trust` on the uplinks:** To allow legitimate DHCP messages on trunk and uplink ports while protecting against rogue DHCP servers.

| VLAN | Name / Role | Subnet | Gateway | Notes |
| :--- | :--- | :--- | :--- | :--- |
| 40 | Guest | `10.65.40.0/24` | Not verified | Isolated with `ACL-GUEST-ISOLATION` |
| 50 | DHCP Server | Not verified | Not verified | Dedicated DHCP server |

## 8. Added Configuration (Edge-Router)
~~~cisco
configure terminal
! Static route to 192.168.20.0/24 through next hop 10.0.1.1
ip route 192.168.20.0 255.255.255.0 10.0.1.1
! Static route to 192.168.30.0/24 through next hop 10.0.1.1
ip route 192.168.30.0 255.255.255.0 10.0.1.1
! Permit the guest subnet (10.65.40.0/24) in the standard NAT ACL
ip access-list standard NAT_TRAFFIC
 permit 10.65.40.0 0.0.0.255
exit
! Remove the wrong NAT overload from GigabitEthernet0/1
no ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload
! Enable NAT overload on GigabitEthernet0/2 (8.8.8.1)
ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/2 overload
! Block guest access to the private networks and allow internet access
ip access-list extended ACL-GUEST-ISOLATION
 deny ip 10.65.40.0 0.0.0.255 10.65.0.0 0.0.255.255
 deny ip 10.65.40.0 0.0.0.255 172.16.0.0 0.0.15.255
 deny ip 10.65.40.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip 10.65.40.0 0.0.0.255 any
exit
end
write memory
~~~

## 9. Change Log
| Device | Action | What exactly | Why |
| :--- | :--- | :--- | :--- |
| Edge-Router | ADDED | Static routes for `192.168.20.0/24` and `192.168.30.0/24` via `10.0.1.1` | Routing between sites |
| Edge-Router | CHANGED | `NAT_TRAFFIC` includes `10.65.40.0/24`; overload on `GigabitEthernet0/2` | NAT access for VLAN 40 |
| Edge-Router | REMOVED | NAT overload on `GigabitEthernet0/1` | Wrong inside/outside interface |
| Edge-Router | ADDED | `ACL-GUEST-ISOLATION` (extended) | Isolation of `10.65.40.0/24` |
| Switches (devices not verified) | ADDED | DHCP server in VLAN 50, DHCP Snooping `trust` on uplinks, `ip helper-address` | Centralized IP assignment (`10.65.99.20`) |

## 10. Test Results
| Source | Destination | Result | Comment |
| :--- | :--- | :--- | :--- |
| `PC-F2-MGMT` | `192.168.10.11` | 0% loss | Passed |
| `PC-F2-MGMT` | `192.168.20.11` | 25% loss | Probably the first ping lost during ARP (not verified) |
| `PC-F2-MGMT` | `192.168.20.12` | 25% loss | Probably the first ping lost during ARP (not verified) |
| `PC-F2-MGMT` | `192.168.30.11` | 100% loss | Open issue |
| `PC-GUEST` | `8.8.8.8` | 0% loss | Passed |
| `PC-GUEST` | `192.168.10.11` | Blocked | As expected |
| `PC-GUEST` | `10.65.99.1` | Blocked | As expected |

### OSPF view from BR-DSW2
~~~
BR-DSW2#sh ip route ospf
O       10.65.250.0 [110/65] via 10.65.254.1, Vlan254
O       172.16.19.0 [110/1065] via 10.65.254.1, Vlan254
O E2    192.168.10.0 [110/20] via 10.65.254.1, Vlan254
O E2    192.168.20.0 [110/20] via 10.65.254.1, Vlan254
O E2    192.168.30.0 [110/20] via 10.65.254.1, Vlan254

BR-DSW2#sh ip ospf nei
Neighbor ID     Pri   State           Address         Interface
2.2.2.2           1   FULL/BDR        10.65.254.2     Vlan254
10.255.255.1      1   FULL/DR         10.65.254.1     Vlan254
~~~
- The HQ networks appear as external type 2 routes (`O E2`, metric 20), so BR-RTR injects them into the branch OSPF domain by redistribution.
- On the Vlan254 segment BR-RTR (`10.255.255.1`) is the DR and BR-DSW1 (`2.2.2.2`) is the BDR. BR-DSW2 is neither.
- Vlan254 on BR-DSW2 has the address `10.65.254.3` (`show ip interface brief`).

### OSPF interface view from BR-RTR
~~~
BR-RTR#sh ip ospf int g0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet address is 10.65.254.1/24, Area 0
  Process ID 1, Router ID 10.255.255.1, Network Type BROADCAST, Cost: 1
  Transmit Delay is 1 sec, State DR, Priority 1
  Designated Router (ID) 10.255.255.1, Interface address 10.65.254.1
  Backup Designated Router (ID) 2.2.2.2, Interface address 10.65.254.2
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
  Neighbor Count is 2, Adjacent neighbor count is 2
    Adjacent with neighbor 2.2.2.2  (Backup Designated Router)
    Adjacent with neighbor 3.3.3.3
~~~
- Vlan254 is a `/24` broadcast segment shared by three OSPF routers (BR-RTR, BR-DSW1, BR-DSW2), so a DR and a BDR are elected. The original `/30` plan could only hold two routers.
- BR-RTR is the DR and is adjacent with both switches. BR-DSW1 is the BDR. BR-DSW2 is adjacent only with the DR and the BDR.

## 11. Open Issues — 100% Packet Loss to 192.168.30.11 (Status: Open / Escalated)
- **Root Cause & Rationale:** End-to-end reachability to `192.168.30.11` remains unconfirmed (Status: **Open / Escalated**). Adding the return route `ip route 10.65.0.0 255.255.0.0 10.65.250.2` on `Edge-Router` (`wr`) did not restore ICMP replies (`ping 192.168.30.11` remained `0/5`). `Dist-Switch-1` has valid RIB entries (`0.0.0.0/0` via `10.0.0.2` and connected `10.0.0.0/30` on `GigabitEthernet0/1`), yet PC `192.168.30.50` (GW `192.168.30.1`) received `Destination host unreachable` from `192.168.30.2` when pinging `10.0.0.2`. Furthermore, `192.168.30.11` is absent from `Access-Switch-1` DHCP snooping bindings (only `.50` and `.52` appear in VLAN 30), and `Access-Switch-1` / `Access-Switch-2` failed `ping 192.168.30.50` (`0/5`). Temporary lab workaround note: `enable secret` was removed on lab devices to speed up troubleshooting and must be restored before final baseline.
- **Affected Devices & CLI Configuration:** `Edge-Router` (return route added), `Dist-Switch-2` (`GUEST_ISOLATION` on `Vlan30`, `Po1(SU)` LACP), `Dist-Switch-1` (RIB verified), `Access-Switch-1` & `Access-Switch-2` (L2/DAI/bindings checked; target host unconfirmed).

~~~cisco
! Edge-Router (return path added during troubleshooting)
configure terminal
ip route 10.65.0.0 255.255.0.0 10.65.250.2
end
write memory

! Temporary lab workaround reminder (revert before final baseline)
! configure terminal
! enable secret <STRONG_SECRET>
! end
! write memory
~~~

- **Verification Commands & Outputs:** `Edge-Router` OSPF neighbors (`2.2.2.2`, `3.3.3.3`, `10.255.255.1`) are `FULL`; `Dist-Switch-2` shows `Po1(SU)` with `Fa0/1(P)` and `Fa0/2(P)`; `Access-Switch-1` shows `DAI` active on VLANs 10/20/30 (`0` drops) and no binding for `192.168.30.11`; `ping 192.168.30.11` returned `0/5` (`0%`).

~~~cisco
show ip route 10.65.0.0 255.255.0.0
show ip ospf nei
show access-lists
show etherchannel sum
show ip arp inspection
show ip dhcp snooping binding
ping 192.168.30.11
~~~

- **CCNA Exam Takeaways / Traps:**
  - A valid RIB entry and `FULL` OSPF adjacencies do not guarantee reachability if the target host is absent/offline or blocked by upstream filtering/ACL placement.
  - Always document temporary security relaxations (such as removing `enable secret`) and close unresolved tickets as `Open / Escalated` rather than false-resolved.

## Section 11 — Lab Note: Temporary Removal of enable secret

### 1. Root Cause & Rationale
- During active troubleshooting of packet loss toward 192.168.30.11 and Access-Switch-1 access checks, enable secret was temporarily removed on lab devices to speed up CLI navigation.
- This is strictly a temporary lab workaround and must be reverted during final hardening.

### 2. Affected Devices & CLI Configuration
- Affected lab devices: Edge-Router, Dist-Switch-2, Access-Switch-1 (pending full verification).
~~~cisco
enable
configure terminal
no enable secret
end
write memory
~~~

### 3. Verification Commands & Outputs
~~~cisco
show running-config
~~~

### 4. CCNA Exam Takeaways
- Never treat lab shortcuts (no enable secret) as a final baseline; always restore strong authentication (enable secret, service password-encryption, SSH login local) after troubleshooting.

## Audit Passes 3-5 & Documentation Closure (Branch Office 2F)

### Root Cause & Rationale
- Closed Audit Passes 3-5 (Layer 3 routing/NAT/ACL, Services/DHCP/NTP, and Security/Hardening) without reopening Section 11 (which remains Open / Escalated).
- Documented verified findings, unverified items (10.65.50.10 UNVERIFIED, SW-ROGUE Fa0/1 UNVERIFIED / disconnected), NAT_TRAFFICE naming check, unused Vlan40 state, and temporary lab note regarding enable secret prior to baseline finalization.

### Affected Devices & CLI Configuration
- Affected devices: BR-RTR, Edge-Router, BR-DSW1, BR-DSW2, Server DHCP, SW-ROGUE (unplugged).
~~~cisco
enable
show ip interface brief
show ip route
show ip ospf neighbor
show ip nat statistics
show access-lists
show ntp status
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp
write memory
~~~

### Verification Commands & Outputs
- BR-DSW1 & BR-DSW2: DHCP snooping enabled on VLANs 10,20,30,40,50,99,254 (operational: none); BR-DSW1 ARP confirms HSRP VIPs 10.65.10.1 and 10.65.99.1, plus SVIs 10.65.10.2, 10.65.99.2, 10.65.254.2.
- Edge-Router: NTP synchronized (stratum 2, ref 8.8.8.8); Vlan40 administratively down; VTY-MGMT-ONLY has 30 deny any before 40 permit 10.65.99.0 (review ordering before baseline); NAT_TRAFFIC includes 10.65.40.0/255.
- Server DHCP: POOL-DATA-10, POOL-MGMT-99, and incomplete serverPool (0.0.0.0 gateway/DNS on 10.65.50.0/24).
- SW-ROGUE Fa0/1: UNVERIFIED (cable removed in prior test; switch remains unconnected).

### CCNA Exam Takeaways / Traps
- Named ACL sequence ordering matters: a deny any entry before a permit statement prevents matching traffic from ever being evaluated.
- Distinguish DHCP snooping administrative enablement from operational state and verify ARP vs binding tables before enabling DAI.
- Treat no enable secret strictly as a temporary lab workaround and restore strong credentials before baseline sign-off.

## Section 11 - 192.168.30.11 Reachability (Open / Escalated)

### Root Cause & Rationale
- Control plane routes exist (Edge-Router static 192.168.30.0/24 via 10.0.1.1 redistributed in OSPF; BR-RTR O E2 192.168.30.0/24 via 10.65.250.1), while data plane reachability fails beyond 10.0.1.1 (0/5 ping, traceroute * * * at hops 3-14).
- Edge-Router ARP lacks 192.168.30.11 and NAT shows Hits: 0, Misses: 117; VTY-MGMT-ONLY contains a shadowed rule (30 deny any before 40 permit 10.65.99.0/24).
- BR-DSW1 and BR-DSW2 have no Vlan30 SVI and no 192.168.30.11 ARP entry; escalation remains with HQ/upstream.

### Affected Devices & CLI Configuration
~~~cisco
en
sh ip route 192.168.30.11
sh ip nat stat
sh access-lists
sh ip arp
wr
~~~

### Verification Commands & Outputs
- BR-RTR traceroute 192.168.30.11: hop 1 10.65.250.1, hop 2 10.0.1.1, hops 3-14 * * *.
- BR-RTR extended ping 192.168.30.11: 0/5 (0 percent success).
- BR-DSW2 sh spanning-tree vlan 30: Fa0/3 Altn BLK, Gi0/2 Root FWD; BR-DSW1 root for VLAN 30.

### CCNA Exam Takeaways / Traps
- Control plane RIB/OSPF presence does not guarantee end-to-end data plane forwarding.
- Standard ACL ordering matters: deny any above permit shadows valid management subnets.

## Section 11 - 192.168.30.11 Reachability (Open / Escalated)

### Root Cause & Rationale
- Control plane routes exist while data plane reachability fails beyond 10.0.1.1 (0/5 ping, traceroute * * * at hops 3-14).
- Edge-Router ARP lacks 192.168.30.11 and NAT shows Hits: 0, Misses: 117; VTY-MGMT-ONLY contains a shadowed rule.
- BR-DSW1 and BR-DSW2 have no Vlan30 SVI and no 192.168.30.11 ARP entry; escalation remains with HQ/upstream.

### Affected Devices & CLI Configuration
en
sh ip route 192.168.30.11
sh ip nat stat
sh access-lists
sh ip arp
wr

### Verification Commands & Outputs
- BR-RTR traceroute 192.168.30.11: hop 1 10.65.250.1, hop 2 10.0.1.1, hops 3-14 * * *.
- BR-RTR extended ping 192.168.30.11: 0/5 (0 percent success).
- BR-DSW2 sh spanning-tree vlan 30: Fa0/3 Altn BLK, Gi0/2 Root FWD; BR-DSW1 root for VLAN 30.

### CCNA Exam Takeaways / Traps
- Control plane RIB/OSPF presence does not guarantee end-to-end data plane forwarding.
- Standard ACL ordering matters: deny any above permit shadows valid management subnets.

## Section 11 - 192.168.30.11 (Open / Escalated)
- Control Plane routes exist; Data Plane fails past 10.0.1.1 (0/5 ping, traceroute * * *).
- Edge-Router ARP lacks 192.168.30.11; NAT Hits 0 Misses 117; VTY-MGMT-ONLY has shadowed deny any.
- BR-DSW1/2 lack Vlan30 SVI; escalated to HQ.
~~~cisco
en
sh ip route 192.168.30.11
sh ip nat stat
sh access-lists
wr
~~~
