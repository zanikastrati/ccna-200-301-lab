# Branch Office - 2 Floors, 65 Users (branch-office-2f-65users)

## 1. Purpose and Design Rationale
This lab models a two-floor branch office (Branch-2F) supporting 65 users for a CCNA 200-301 portfolio (ccna-200-301-lab).
- Segmentation (65 users across 2 floors): Separates user data (VLAN 10: 10.65.10.0/24 and 192.168.10.0/24 lab segment), management (VLAN 99: 10.65.99.0/24), and the point-to-point router uplink (VLAN 254: 10.65.254.0/30; OSPF transit links on 10.65.250.0/30, 10.0.1.0/30, and 172.16.19.0/30).
- Hierarchical topology: BR-RTR (ISR4321) and Edge-Router in OSPF Area 0, BR-DSW1 and BR-DSW2 (3560-24PS) Layer 3 distribution switches for inter-VLAN routing and HSRP redundancy, and BR-ASW1 and BR-ASW2 (2960-24TT) access switches.
- Troubleshooting and hardening: Covers enable password lockout recovery, cable/port mapping fixes, Native VLAN mismatch resolution (254 vs 1), HSRP/STP verification, OSPF Area 0 LSDB/RIB troubleshooting, return-path routing for VLAN 99/10, SSHv2, management VTY ACL, and access port security.

## 2. Topology, Devices, and Links
- Edge & Core Routers: BR-RTR (Cisco ISR4321, RID 10.255.255.1), Edge-Router (OSPF router-id 1.1.1.1)
- Distribution Switches: BR-DSW1 (Cisco 3560-24PS, RID 2.2.2.2), BR-DSW2 (Cisco 3560-24PS, RID 3.3.3.3)
- Access Switches: BR-ASW1 (Cisco 2960-24TT), BR-ASW2 (Cisco 2960-24TT)
- Endpoints: PC-F1-DATA (10.65.10.11), PC-F1-MGMT (10.65.99.11), PC-F2-DATA, PC-F2-MGMT (10.65.99.2 hop / VLAN 99), PC-STAFF (192.168.10.51/24, gateway 192.168.10.1)
- Router-to-Distribution Uplink: BR-RTR Gig0/0/0 <-> BR-DSW1 Gig0/1 (access in VLAN 254, 10.65.254.0/30); BR-RTR Serial0/1/0 (10.65.250.2) <-> upstream link (10.65.250.1)
- Distribution-to-Distribution Links: BR-DSW1 <-> BR-DSW2 (Gig0/2 <-> Gig0/2 and Fa0/2 <-> Fa0/3, plus Vlan254 OSPF adjacency)
- Distribution-to-Access Links: BR-DSW1 Fa0/3 <-> BR-ASW1 Gig0/1; BR-DSW1 Fa0/5 <-> BR-ASW2 Gig0/1; BR-DSW2 Fa0/4 / Fa0/5 <-> access switches per floor cabling
- Access-to-Endpoint Links: BR-ASW1 Fa0/1 (VLAN 10) -> PC-F1-DATA, Fa0/6 (VLAN 99) -> PC-F1-MGMT; BR-ASW2 Fa0/1 (VLAN 10) -> PC-F2-DATA, Fa0/6 (VLAN 99) -> PC-F2-MGMT

## 3. IP Addressing and VLAN Plan
- VLAN 10 (Data): 10.65.10.0/24 (255.255.255.0) | HSRP VIP: 10.65.10.1 | BR-DSW1 SVI: 10.65.10.2 | BR-DSW2 SVI: 10.65.10.3 | PC-F1-DATA: 10.65.10.11 (plus 192.168.10.0/24 staff segment with PC-STAFF at 192.168.10.51 and gateway 192.168.10.1)
- VLAN 99 (Management): 10.65.99.0/24 (255.255.255.0) | HSRP VIP: 10.65.99.1 | BR-DSW1 SVI: 10.65.99.2 | BR-DSW2 SVI: 10.65.99.3 | PC-F1-MGMT: 10.65.99.11
- VLAN 254 (Router Uplink): 10.65.254.0/30 (255.255.255.252) | BR-RTR Gig0/0/0: 10.65.254.1 | BR-DSW1 Vlan254: 10.65.254.2

## 4. Redundancy, Spanning Tree, and Security Hardening
- HSRP (version 2): Group 10 (VIP 10.65.10.1) and Group 99 (VIP 10.65.99.1); BR-DSW1 Active (priority 110, preempt), BR-DSW2 Standby (priority 100, preempt).
- Spanning Tree (VLAN 99): BR-DSW2 acts as Root Bridge; BR-DSW1 forwards via Gi0/2 (Root FWD) and keeps Fa0/2 in Altn BLK to prevent Layer 2 loops.
- OSPF (Area 0): Adjacencies verified across BR-RTR, BR-DSW1, BR-DSW2, and Edge-Router; Network LSA for 192.168.10.3 (/24) present in LSDB with attached routers 2.2.2.2 and 3.3.3.3.
- SSHv2 & VTY ACL: RSA 2048 keys generated, SSH enabled on BR-RTR, BR-DSW1, and BR-DSW2; MGMT-VTY-ACL on BR-DSW1/2 permits 10.65.99.0/24 and denies other sources on VTY.
- Port Security (BR-ASW1 & BR-ASW2): Enabled on active access ports Fa0/1 and Fa0/6 with maximum 2 MAC addresses, sticky learning, and restrict violation mode (trunk ports Gig0/1 and Gig0/2 excluded).

## 5. Root Cause and Resolution
- Enable password lockout on BR-RTR: Resolved after reboot password mismatch by resetting/reconfiguring BR-RTR, setting enable secret and local admin credentials, and reapplying static routes for 10.65.10.0/24 and 10.65.99.0/24 via 10.65.254.2.
- Uplink cabling and Native VLAN mismatch (0/5 ping): Fixed missing neighbor visibility on BR-RTR Gig0/0/0 and resolved %CDP-4-NATIVE_VLAN_MISMATCH (254 vs 1) by cabling BR-RTR Gig0/0/0 to BR-DSW1 Gig0/1, configuring Gig0/1 as access VLAN 254, bringing up Vlan254 (10.65.254.2/30), and setting default route 0.0.0.0/0 -> 10.65.254.1.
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

## 7. Përditësim (Lab 07): Guest VLAN 40, DHCP, NAT dhe routing mes degëve
Ky seksion shton ndryshimet e Lab 07 (shih `labs/07-branch-network-segmentation/notes.md`) pa ndryshuar seksionet 1-6 ekzistuese. [DUHET KONFIRMUAR: a është Edge-Router = BR-RTR?]

- **Pse izolimi i Guest (VLAN 40):** Për të ndarë trafikun e mysafirëve (`10.65.40.0/24`) nga rrjetet e brendshme (`10.65.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`) duke lejuar daljen në internet.
- **Pse NAT overload te Gi0/2 dhe jo Gi0/1:** Ndërfaqja `GigabitEthernet0/2` mban `8.8.8.1`, ndaj overload-i u zhvendos atje dhe u hoq lidhja e gabuar te `GigabitEthernet0/1`.
- **Pse `ip helper-address`:** Për të përcjellë kërkesat DHCP nga VLAN-et e klientëve te serveri i centralizuar në VLAN 50.
- **Pse DHCP Snooping `trust` te uplink:** Për të lejuar mesazhet e ligjshme DHCP nga portat trunk/uplink duke mbrojtur kundër serverëve të paautorizuar DHCP.

| VLAN | Emri / Roli | Subneit | Gateway | Shënime |
| :--- | :--- | :--- | :--- | :--- |
| 40 | Guest | `10.65.40.0/24` | [DUHET KONFIRMUAR] | Izoluar me `ACL-GUEST-ISOLATION` |
| 50 | DHCP Server | [DUHET KONFIRMUAR] | [DUHET KONFIRMUAR] | Server i dedikuar DHCP |

## 8. Konfigurimet e shtuara
~~~cisco
configure terminal
! Shton static route për rrjetin 192.168.20.0/24 përmes next-hop 10.0.1.1
ip route 192.168.20.0 255.255.255.0 10.0.1.1
! Shton static route për rrjetin 192.168.30.0/24 përmes next-hop 10.0.1.1
ip route 192.168.30.0 255.255.255.0 10.0.1.1
! Lejon subnet-in e Guest (10.65.40.0/24) në ACL standarde të NAT-it
ip access-list standard NAT_TRAFFIC
 permit 10.65.40.0 0.0.0.255
exit
! Heq NAT overload-in e gabuar nga GigabitEthernet0/1
no ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload
! Aktivizon NAT overload në GigabitEthernet0/2 (8.8.8.1)
ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/2 overload
! Bllokon qasjen e Guest në rrjetet private dhe lejon daljen në internet
ip access-list extended ACL-GUEST-ISOLATION
 deny ip 10.65.40.0 0.0.0.255 10.65.0.0 0.0.255.255
 deny ip 10.65.40.0 0.0.0.255 172.16.0.0 0.0.15.255
 deny ip 10.65.40.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip 10.65.40.0 0.0.0.255 any
exit
end
write memory
~~~

## 9. Historiku i ndryshimeve
| Pajisja | Veprimi | Çfarë saktësisht | Pse |
| :--- | :--- | :--- | :--- |
| Edge-Router [DUHET KONFIRMUAR: a është Edge-Router = BR-RTR?] | SHTUAR | Static routes për `192.168.20.0/24` dhe `192.168.30.0/24` via `10.0.1.1` | Routing mes degëve |
| Edge-Router [DUHET KONFIRMUAR: a është Edge-Router = BR-RTR?] | NDRYSHUAR | `NAT_TRAFFIC` përfshin `10.65.40.0/24`; overload te `GigabitEthernet0/2` | Dalje NAT për VLAN 40 |
| Edge-Router [DUHET KONFIRMUAR: a është Edge-Router = BR-RTR?] | HEQUR | NAT overload te `GigabitEthernet0/1` | Lidhje e gabuar inside/outside |
| Edge-Router [DUHET KONFIRMUAR: a është Edge-Router = BR-RTR?] | SHTUAR | `ACL-GUEST-ISOLATION` (extended) | Izolim i `10.65.40.0/24` |
| Switch-at / Degët [DUHET KONFIRMUAR] | SHTUAR | DHCP Server në VLAN 50, DHCP Snooping `trust` në uplink, `ip helper-address` | Shpërndarje e centralizuar IP (`10.65.99.20`) |

## 10. Rezultatet e testeve
| Burimi | Destinacioni | Rezultati | Koment |
| :--- | :--- | :--- | :--- |
| `PC-F2-MGMT` | `192.168.10.11` | 0% loss | Kaluar |
| `PC-F2-MGMT` | `192.168.20.11` | 25% loss | ping-u i parë humbet gjatë ARP [DUHET KONFIRMUAR] |
| `PC-F2-MGMT` | `192.168.20.12` | 25% loss | ping-u i parë humbet gjatë ARP [DUHET KONFIRMUAR] |
| `PC-F2-MGMT` | `192.168.30.11` | 100% loss | PROBLEM I HAPUR |
| `PC-GUEST` | `8.8.8.8` | 0% loss | Kaluar |
| `PC-GUEST` | `192.168.10.11` | bllokuar | siç pritej |
| `PC-GUEST` | `10.65.99.1` | bllokuar | siç pritej |

## 11. Probleme të hapura
- **`192.168.30.11` (100% loss):** Mbetet i paqartë shkaku i humbjes së plotë; rekomandohet kontrolli i hostit, gateway-it dhe konfigurimit të VLAN 30.
- **SVI `Vlan40` te `Edge-Router` (`unassigned`, `up/down`):** Rekomandohet verifikimi dhe pastrimi nëse nuk përdoret.
- **ACL e tepërt `NAT_TRAFFICE` (typo):** Rekomandohet verifikimi dhe heqja nëse është kopje e papërdorur.
- **Përputhja e pajisjeve:** [DUHET KONFIRMUAR: a është Edge-Router = BR-RTR?] dhe konfirmimi i subnet-it të VLAN 50.