# Complete Topology Command Cheat Sheet (CCNA 200-301)

Reference guide built strictly from verified configurations and `show` outputs in `Master_Topologjia_CCNA.txt` (Labs 01-26 and `designs/branch-office-2f-65users`). Any item not present in the source outputs is marked as `NOT VERIFIED`.

---

## 1. Edge-Router (CISCO2911/K9)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| `hostname Edge-Router`<br>`service password-encryption`<br>`ip domain-name lab.local`<br>`ip name-server 8.8.8.8`<br>`username admin privilege 15 secret 5 ...`<br>`ntp server 8.8.8.8`<br>`ntp master 3`<br>`logging 8.8.8.8`<br>`snmp-server community LabRO#2026 RO`<br>`line vty 0 4` -> `access-class VTY-MGMT-ONLY in` / `login local` / `transport input ssh` | **Basic, SSH & Management Plane:** HQ edge router. NTP synced to `8.8.8.8`. **CCNA Trap:** in `VTY-MGMT-ONLY`, `30 deny any` appears before `40 permit 10.65.99.0 0.0.0.255`, blocking branch management SSH unless resequenced. |
| `interface GigabitEthernet0/0` (`10.0.0.2/30`, `ip ospf cost 10`, `ip nat inside`, `service-policy output PM-LAB-19-QOS`)<br>`interface GigabitEthernet0/1` (`10.0.1.2/30`, `ip nat inside`, `WAN_CONNECTION_TO_INTERNET`)<br>`interface GigabitEthernet0/2` (`8.8.8.1/24`, `ip ospf cost 20`, `ip nat outside`)<br>`interface Serial0/3/0` (`10.65.250.1/30`, `LINK-BR-RTR-SE0/1/0`) | **Interfaces & L3 Uplinks:** `Vlan1` and `Vlan40` are `shutdown`. `Serial0/3/1` has `clock rate 2000000` (no IP). |
| `router ospf 1`<br>`router-id 1.1.1.1`<br>`log-adjacency-changes`<br>`redistribute static subnets`<br>`network 10.0.0.0 0.0.0.3 area 0`<br>`network 10.0.1.0 0.0.0.3 area 0`<br>`network 10.65.250.0 0.0.0.3 area 0`<br>`network 172.16.19.0 0.0.0.3 area 0` | **OSPF Area 0:** Redistributes static routes into OSPF. Static routes: `192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24` -> `10.0.1.1`; `10.65.99.0/24` -> `10.65.250.2`; `10.65.0.0/16` -> `10.65.250.2`. Neighbors: `2.2.2.2` (`10.0.0.1`), `3.3.3.3` (`10.0.1.1`), `10.255.255.1` (`10.65.250.2`). |
| `interface Tunnel0`<br>`ip address 172.16.19.1 255.255.255.252`<br>`mtu 1476`<br>`tunnel source GigabitEthernet0/1`<br>`tunnel destination 10.0.1.1`<br>`ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/2 overload` | **GRE Tunnel & NAT/PAT:** `MTU 1476` prevents fragmentation overhead on GRE/IP. PAT translates `NAT_TRAFFIC` out `Gig0/2`. |
| `ip access-list standard NAT_TRAFFIC` (`permit 192.168.0.0 0.0.255.255`, `permit 10.65.40.0 0.0.0.255`)<br>`ip access-list standard NAT_TRAFFICE` (`permit 192.168.10.0/24`, `20.0/24`, `30.0/24`)<br>`ip access-list standard VTY-MGMT-ONLY` (`permit 192.168.20.0/24`, `10.0/24`, `deny any`, `permit 10.65.99.0/24`)<br>`ip access-list extended QOS-MGMT-VOICE` (`permit tcp any any eq 22`, `permit udp any any range 16384 32767`)<br>`ip access-list extended ACL-GUEST-ISOLATION` (`deny 10.65.40.0/24 -> 10.65.0.0/16 & 192.168.0.0/16`, `permit 10.65.40.0/24 any`) | **ACLs & QoS:** `class-map CM-PRIORITY` matches `QOS-MGMT-VOICE`; `policy-map PM-LAB-19-QOS` uses `fair-queue` in `class-default`, applied outbound on `Gig0/0`. |

---

## 2. Dist-Switch-1 & Dist-Switch-2 (HQ Layer 3 Distribution)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| `ip routing`<br>`interface Vlan1` -> `shutdown`<br>`line vty 0 4` -> `login`<br>`cdp run` / `lldp run`<br>`snmp-server community LabRO#2026 RO` | **Basic & L3 Routing:** `Dist-Switch-1` (RID `2.2.2.2`): `Vlan10` `192.168.10.2/24`, `Vlan20` `192.168.20.2/24`, `Vlan30` `192.168.30.2/24`, `rapid-pvst`. `Dist-Switch-2` (RID `3.3.3.3`): `Gi0/1` (`no switchport`) `10.0.1.1/30`, `Vlan10` `192.168.10.3/24`, `Vlan20` `192.168.20.3/24`, `Vlan30` `192.168.30.3/24`, `no service dhcp`, `rapid-pvst`, `S* 0.0.0.0/0 [1/0] via 10.0.1.2`. |
| `Po1(SU)` LACP (`Fa0/1(P)`, `Fa0/2(P)`)<br>`Gig0/2` trunk (`802.1q`, Native VLAN `1`, VLANs `1,10,20,30`)<br>`Fa0/10` trunk on `Dist-Switch-1` (Native VLAN `20`, allowed `10,20,30` to `WLC-HQ-01`) | **Trunking & EtherChannel:** `Dist-Switch-1` <-> `Dist-Switch-2` over `Po1(SU)` LACP. **Note:** `Dist-Switch-2` `sh int trunk` shows `Po1` forwarding state `none` (verify STP/link state). |
| `ip access-list extended GUEST_ISOLATION`<br>`permit udp any any eq bootps`<br>`permit ip 192.168.30.0 0.0.0.255 host 192.168.30.1`<br>`deny ip 192.168.30.0 0.0.0.255 192.168.0.0 0.0.255.255`<br>`deny ip 192.168.30.0 0.0.0.255 10.0.0.0 0.255.255.255`<br>`deny ip 192.168.30.0 0.0.0.255 172.16.0.0 0.15.255.255`<br>`permit ip 192.168.30.0 0.0.0.255 any` | **Guest Isolation ACL (`Dist-Switch-2`):** Blocks RFC1918 destinations (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`) while allowing DHCP (`bootps`) and gateway (`192.168.30.1`). |
| **HSRP / DHCP Snooping / DAI Config Lines** | `NOT VERIFIED` in raw running-config excerpts (gateway `192.168.10.1` referenced for `PC-STAFF`). |

---

## 3. Access-Switch-1 & Access-Switch-2 (HQ Access Layer)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| `Access-Switch-1`: `spanning-tree mode rapid-pvst`, `Vlan1` `shutdown`, `Fa0/1-3` (access VLANs `10/20/30`), `Fa0/6` (trunk, Native VLAN `20`), `Gig0/1-2` (trunks, Native VLAN `1`, `Gi0/1` RSTP Root Port `FWD`). | **VLANs, Trunking & STP:** `Gig0/1` connects to `Dist-Switch-1 Gig0/2`; `Gig0/2` connects to `Dist-Switch-2 Gig0/2`. |
| `Access-Switch-2`: `spanning-tree mode pvst`, `Vlan1` `shutdown`, `Po2(SU)` (`Fa0/21-22`, LACP `active`, 802.1Q trunk, allowed VLANs `10,20`), `Fa0/1` -> `PC-HR` (VLAN `10 STAFF`), `Fa0/2` -> `PC-SALES` (VLAN `20 IT`). | **EtherChannel & Access Ports:** Connected to `Dist-Switch-1` over `Po2(SU)`. |
| **SSH / Port Security / DAI** | `NOT VERIFIED` in raw running-config excerpts. |

---

## 4. BR-RTR (Cisco ISR4321 — Branch Office 2F)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| `interface GigabitEthernet0/0/0` (`10.65.254.1`) — `up/up`<br>`interface GigabitEthernet0/0/1` (`10.65.50.1`) — `up/up`<br>`interface Serial0/1/0` (`10.65.250.2`) — `up/up`<br>`interface Serial0/1/1` (`unassigned`) — `admin down/down` | **Interfaces & Uplinks:** `Gig0/0/0` connects to `BR-DSW1 Gig0/1` (VLAN `254`, `10.65.254.0/24`). `Gig0/0/1` serves `Servers-Local` (VLAN `50`, `10.65.50.0/24`). `Se0/1/0` links to `Edge-Router Se0/3/0` (`10.65.250.1/30`). |
| `router ospf 1`<br>`router-id 10.255.255.1`<br>`log-adjacency-changes`<br>`passive-interface default`<br>`no passive-interface GigabitEthernet0/0/0`<br>`no passive-interface Serial0/1/0`<br>`network 10.65.254.0 0.0.0.255 area 0`<br>`network 10.65.250.0 0.0.0.3 area 0` | **OSPF Area 0:** Learns default route `O*E2 0.0.0.0/0 [110/1] via 10.65.250.1` and HQ subnets (`192.168.10.0/24`, `20.0/24`, `30.0/24`). **CCNA Trap:** `O E2 10.65.99.0/24 [110/20] via 10.65.250.1` is learned back from `Edge-Router` instead of local branch LAN unless static route containment is applied. |
| **SSH, NAT, ACLs** | `NOT VERIFIED` in raw running-config excerpts. |

---

## 5. BR-DSW1 & BR-DSW2 (Cisco 3560-24PS — Branch Distribution)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| `BR-DSW2` SVIs: `Vlan10` `10.65.10.3`, `Vlan99` `10.65.99.3`, `Vlan254` `10.65.254.3`, `Vlan1` `admin down`.<br>Active ports on `BR-DSW2`: `Fa0/3`, `Fa0/4`, `Fa0/5`, `Gig0/2` (`up/up`). | **SVIs & Uplinks:** `BR-DSW1` (RID `2.2.2.2`) and `BR-DSW2` (RID `3.3.3.3`) link via `Gig0/2 <-> Gig0/2` and `Fa0/2 <-> Fa0/3`. |
| `BR-DSW1`:<br>`interface vlan 99`<br>`no ip helper-address 10.65.50.1`<br>`ip helper-address 10.65.50.10` | **DHCP Relay:** Updated from `10.65.50.1` to `10.65.50.10` on `Vlan99`. Follow-up `PC-F1-DATA` `ipconfig /renew` returned `DHCP request failed.` (pending verification). |
| **HSRP, OSPF, STP, EtherChannel, SSH** | `NOT VERIFIED` in raw running-config excerpts. |

---

## 6. BR-ASW1 & BR-ASW2 (Cisco 2960-24TT — Branch Access)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| VLANs: `10` (`Data-Users`), `20` (`Voice-VoIP`), `30` (`WiFi-Corp`), `40` (`WiFi-Guest`), `50` (`Servers-Local`), `99` (`Management`), `254` (`RTR-Uplink`). | **VLAN Segmentation:** Verified active VLAN database across branch access layer. `BR-DSW1 Fa0/3 <-> BR-ASW1 Gig0/1`; `BR-DSW1 Fa0/5 <-> BR-ASW2 Gig0/1`. |
| **SSH, Port Security, BPDU Guard, DHCP Snooping** | `NOT VERIFIED` in raw running-config excerpts. |

---

## 7. WLC (`WLC-HQ-01`) & AP (`AP-FL1-01`)

| CLI Configuration / Commands | Role & CCNA Notes |
| :--- | :--- |
| `NOT VERIFIED` | Integrated via `Dist-Switch-1 Fa0/10` trunk (Native VLAN `20`, allowed `10,20,30`). No raw WLC CLI config present in source excerpts. |
