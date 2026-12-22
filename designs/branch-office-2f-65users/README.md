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

## 11. Open Issues
- **`192.168.30.11` (100% loss):** The cause is not known yet. Check the host, its gateway and the VLAN 30 configuration.
- **SVI `Vlan40` on Edge-Router (`unassigned`, `up/down`):** Verify it and remove it if it is not used.
- **Unused ACL `NAT_TRAFFICE` (typo):** Verify it and remove it if it is an unused copy.
- **VLAN 40 gateway and VLAN 50 subnet:** Not verified yet.
- **Duplicate OSPF router IDs:** BR-DSW1 and BR-DSW2 use `2.2.2.2` and `3.3.3.3`, the same IDs as the HQ distribution switches. This is harmless only while HQ and the branch stay in separate OSPF domains. Unique router IDs would remove any ambiguity.
- **Where `ACL-GUEST-ISOLATION` is applied:** The interface and direction are not recorded. Dist-Switch-1 also defines an ACL with this name, but it is not applied to any interface there (its VLAN 30 SVI uses a different ACL, `GUEST_ISOLATION`).

## Pika 1 & 2 — Mbyllja e dokumentimit (DHCP Relay, Snooping, BPDU Guard, Subnetting)
- **DHCP Relay & Snooping:** **VLAN 10** dhe **VLAN 99** me `ip helper-address` dhe **DHCP Snooping** (`trust` në **Trunk** / **Uplink**).
- **Port Security / BPDU Guard:** `err-disabled` te `BR-ASW1` `Fa0/7` (verifikim dhe rikthim me `shutdown` / `no shutdown` pasi të hiqet burimi i **BPDU**).
- **Subnetting Seria 3:** E mbyllur dhe e lidhur me dokumentimin e **Branch**.
- **Sinkronizimi Git:** Bazuar në `origin/main` (`f1478d7`) pa `--force`.

```cisco
show ip dhcp snooping
show interfaces status err-disabled
show ip route
## Pika 1 & 2 — Mbyllja e plotë e dokumentimit (DHCP Relay, Snooping, BPDU Guard, Subnetting)

### 1. DHCP Relay & zgjidhja e Route Overlap (VLAN 10 & VLAN 99)
- **Problemi:** **DHCP** **Relay** për **VLAN 10** dhe **VLAN 99** hasi në mbivendosje/rrëmbim rruge (**Route Hijacking** / **Overlap**) nga **HQ** nëpërmjet **OSPF** (Open Shortest Path First), duke penguar marrjen e saktë të **IP Address** dhe **Default Gateway** nga **Server DHCP** (`10.65.50.10`).
- **Zgjidhja:** U shtuan **Static Route** specifike në `BR-RTR` (`10.65.10.0/24` dhe `10.65.99.0/24` drejt `10.65.254.2`) për të mbrojtur fluksin e **DHCP** **Relay**.
- **Verifikimi:** Klientët `PC-F1-DATA`, `PC-F2-DATA`, `PC-F1-MGMT` dhe `PC-F2-MGMT` morën **IP Address** dhe **Gateway** saktë.

### 2. Layer 2 Security — DHCP Snooping
- **Shtrirja:** Aktivizuar dhe verifikuar në `BR-DSW1`, `BR-ASW1` dhe `BR-ASW2` me **Trust** në **Trunk** / **Uplink** drejt **Gateway**/**DHCP** path.
- **Kufizimi i simulimit:** Në **Packet Tracer**, **DHCP Snooping** **Binding Table** mund të shfaqë `operational: none` ose `Lease 0` edhe kur funksioni është aktiv; kjo u dokumentua si kufizim mjedisi, jo defekt konfigurimi.

### 3. BPDU Guard — Si u shtua, u lidh, u konfigurua dhe u testua (`BR-ASW1` `Fa0/7`)
1. **Shtimi i pajisjes:** Në topologji u shtua një **Switch** i dytë testues (`2960-24TT`), i emërtuar `SW-ROGUE`, për të simuluar një **Rogue Switch** që dërgon **BPDU** (Bridge Protocol Data Unit).
2. **Lidhja fizike:** U lidh `BR-ASW1` (`FastEthernet0/7`) me `SW-ROGUE` (`FastEthernet0/1`) me kabllo **Copper Straight-Through** (pas provës fillestare me **PC**, e cila nuk gjeneron **BPDU**).
3. **Konfigurimi në `BR-ASW1`:**
   ```cisco
   configure terminal
   interface FastEthernet0/7
    switchport mode access
    switchport access vlan 10
    spanning-tree portfast
    spanning-tree bpduguard enable
    no shutdown
   end