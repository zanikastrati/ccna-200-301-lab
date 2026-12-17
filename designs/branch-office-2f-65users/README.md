# Branch Office - 2 Floors, 65 Users (branch-office-2f-65users)

## 1. Purpose and Design Rationale
This lab models a two-floor branch office (Branch-2F) supporting 65 users for a CCNA 200-301 portfolio (ccna-200-301-lab).
- Segmentation (65 users across 2 floors): Separates user data (VLAN 10: 10.65.10.0/24), management (VLAN 99: 10.65.99.0/24), and the point-to-point router uplink (VLAN 254: 10.65.254.0/30).
- Hierarchical topology: BR-RTR (ISR4321) edge router, BR-DSW1 and BR-DSW2 (3560-24PS) Layer 3 distribution switches for inter-VLAN routing and HSRP redundancy, and BR-ASW1 and BR-ASW2 (2960-24TT) access switches.
- Troubleshooting and hardening: Covers enable password lockout recovery, cable/port mapping fixes, Native VLAN mismatch resolution (254 vs 1), HSRP/STP verification, SSHv2, management VTY ACL, and access port security.

## 2. Topology, Devices, and Links
- Edge Router: BR-RTR (Cisco ISR4321)
- Distribution Switches: BR-DSW1 (Cisco 3560-24PS), BR-DSW2 (Cisco 3560-24PS)
- Access Switches: BR-ASW1 (Cisco 2960-24TT), BR-ASW2 (Cisco 2960-24TT)
- Endpoints: PC-F1-DATA (10.65.10.11), PC-F1-MGMT (10.65.99.11), PC-F2-DATA, PC-F2-MGMT
- Router-to-Distribution Uplink: BR-RTR Gig0/0/0 <-> BR-DSW1 Gig0/1 (access in VLAN 254, 10.65.254.0/30)
- Distribution-to-Distribution Links: BR-DSW1 <-> BR-DSW2 (Gig0/2 <-> Gig0/2 and Fa0/2 <-> Fa0/3)
- Distribution-to-Access Links: BR-DSW1 Fa0/3 <-> BR-ASW1 Gig0/1; BR-DSW1 Fa0/5 <-> BR-ASW2 Gig0/1; BR-DSW2 Fa0/4 / Fa0/5 <-> access switches per floor cabling
- Access-to-Endpoint Links: BR-ASW1 Fa0/1 (VLAN 10) -> PC-F1-DATA, Fa0/6 (VLAN 99) -> PC-F1-MGMT; BR-ASW2 Fa0/1 (VLAN 10) -> PC-F2-DATA, Fa0/6 (VLAN 99) -> PC-F2-MGMT

## 3. IP Addressing and VLAN Plan
- VLAN 10 (Data): 10.65.10.0/24 (255.255.255.0) | HSRP VIP: 10.65.10.1 | BR-DSW1 SVI: 10.65.10.2 | BR-DSW2 SVI: 10.65.10.3 | PC-F1-DATA: 10.65.10.11
- VLAN 99 (Management): 10.65.99.0/24 (255.255.255.0) | HSRP VIP: 10.65.99.1 | BR-DSW1 SVI: 10.65.99.2 | BR-DSW2 SVI: 10.65.99.3 | PC-F1-MGMT: 10.65.99.11
- VLAN 254 (Router Uplink): 10.65.254.0/30 (255.255.255.252) | BR-RTR Gig0/0/0: 10.65.254.1 | BR-DSW1 Vlan254: 10.65.254.2

## 4. Redundancy, Spanning Tree, and Security Hardening
- HSRP (version 2): Group 10 (VIP 10.65.10.1) and Group 99 (VIP 10.65.99.1); BR-DSW1 Active (priority 110, preempt), BR-DSW2 Standby (priority 100, preempt).
- Spanning Tree (VLAN 99): BR-DSW2 acts as Root Bridge; BR-DSW1 forwards via Gi0/2 (Root FWD) and keeps Fa0/2 in Altn BLK to prevent Layer 2 loops.
- SSHv2 & VTY ACL: RSA 2048 keys generated, SSH enabled on BR-RTR, BR-DSW1, and BR-DSW2; MGMT-VTY-ACL on BR-DSW1/2 permits 10.65.99.0/24 and denies other sources on VTY.
- Port Security (BR-ASW1 & BR-ASW2): Enabled on active access ports Fa0/1 and Fa0/6 with maximum 2 MAC addresses, sticky learning, and restrict violation mode (trunk ports Gig0/1 and Gig0/2 excluded).

## 5. Root Cause and Resolution
- Enable password lockout on BR-RTR: Resolved after reboot password mismatch by resetting/reconfiguring BR-RTR, setting enable secret and local admin credentials, and reapplying static routes for 10.65.10.0/24 and 10.65.99.0/24 via 10.65.254.2.
- Uplink cabling and Native VLAN mismatch (0/5 ping): Fixed missing neighbor visibility on BR-RTR Gig0/0/0 and resolved %CDP-4-NATIVE_VLAN_MISMATCH (254 vs 1) by cabling BR-RTR Gig0/0/0 to BR-DSW1 Gig0/1, configuring Gig0/1 as access VLAN 254, bringing up Vlan254 (10.65.254.2/30), and setting default route 0.0.0.0/0 -> 10.65.254.1.
- CLI syntax adjustments in IOS lab environment: Used interactive RSA key generation with 2048-bit modulus, standard username secret syntax, and standard ACL deny any without unsupported log keyword.

## 6. Verification
- BR-RTR -> 10.65.254.2: 100% (5/5)
- BR-RTR -> 10.65.10.11: 100% (5/5)
- BR-RTR -> 10.65.99.11: 100% (5/5)
- PC-F1-DATA -> 10.65.254.1: 0% loss (4/4)
- PC-F1-DATA -> 10.65.99.11: 0% loss (4/4)
- HSRP & SSH/ACL/Port Security: Verified Active/Standby states, RSA 2048 SSHv2 enablement, VTY ACL application on BR-DSW1/2, and sticky port security on BR-ASW1/2 Fa0/1 and Fa0/6.

### Distribution Layer Interconnects (`BR-DSW1` <-> `BR-DSW2`)

- **Active Physical Links (Retained):**
  - `BR-DSW1 Gig0/2` <-> `BR-DSW2 Gig0/2`: Primary Gigabit 802.1Q trunk (`cost 4`, `FWD` for allowed VLANs `10,20,30,40,50,99,254`).
  - `BR-DSW1 Fa0/2` <-> `BR-DSW2 Fa0/3`: Secondary FastEthernet 802.1Q trunk (`cost 19`, loop-free under STP as backup path).
- **EtherChannel / LACP Status:**
  - Attempted LACP group `Po1` on `Fa0/2` was removed (`no channel-group`, `0` channel-groups active) after verifying asymmetric port mapping (`Fa0/2` on `BR-DSW1` connected to `Fa0/3` on `BR-DSW2`) and mixed link speeds (`Gig0/2` vs `Fa0/2`/`Fa0/3`).
- **Verification & State:**
  - Trunking verified via `show interfaces trunk` and STP state via `show spanning-tree vlan 10`; running configurations saved to NVRAM (`write memory`) on both distribution switches.

## Branch-2F — L2 Security, VLAN 99 DHCP & Verification

### Topology & Path
- **Client:** `PC-F2-MGMT` -> `BR-ASW2` (`Fa0/6`, access VLAN `99`, sticky MAC `0090.0C4E.5D86`)
- **Uplinks:** `BR-ASW2` (`Gig0/2` trunk) -> `BR-DSW2` (`Fa0/5` trunk) -> `BR-DSW1` (`SVI Vlan99` `10.65.99.2/24`, `ip helper-address 10.65.254.1`) -> `BR-RTR` (`Gi0/0/0` `10.65.254.1/24`, DHCP pool `10.65.99.0/24`)
- **IP Lease:** `PC-F2-MGMT` (`ipconfig /release` -> `ipconfig /renew`) obtained `10.65.99.12/24`, gateway `10.65.99.1`, DNS `8.8.8.8`.

### Key Configurations & L2 Security
- **DHCP Pool (`BR-RTR`):** Excluded `10.65.99.1`–`10.65.99.10`, configured pool for `10.65.99.0/24` with `default-router 10.65.99.1` and `dns-server 8.8.8.8`.
- **Relay & SVI (`BR-DSW1`):** Enabled `ip routing` and `ip helper-address 10.65.254.1` on `interface Vlan99`.
- **Trunks, STP, DHCP Snooping & DAI:** Verified 802.1Q trunks (`10,20,30,40,50,99,254`), STP VLAN 99 states (`Fa0/3`, `Fa0/5`, `Gi0/2` forwarding on `BR-DSW1`; `Fa0/2` `Altn BLK`), sticky MAC `0090.0C4E.5D86` on `BR-ASW2` `Fa0/6`, DHCP Snooping bindings, DAI statistics, and saved with `write memory`.

### Tips & Tricks
- Always mark infrastructure/uplink ports as trusted for **DHCP Snooping** and **DAI** so DHCP replies and legitimate ARP traffic are not dropped.
- **DAI** validates dynamic DHCP leases against the Snooping binding table; static hosts require static ARP ACLs or trusted ports.
- Confirm VLAN `99` is allowed on every trunk in the path before troubleshooting DHCP or moving on to **OSPF**.

## OSPF Area 0 Dynamic Routing Configuration and Verification

### 1. OSPF Design and Transit Addressing
- Routing domain: OSPF Process 1 in Area 0 across BR-RTR (Router ID 1.1.1.1), BR-DSW1 (Router ID 2.2.2.2), and BR-DSW2 (Router ID 3.3.3.3).
- Transit subnet: VLAN 254 standardized to 10.65.254.0/24 (255.255.255.0) with BR-RTR Gi0/0/0 at 10.65.254.1, BR-DSW1 Vlan254 at 10.65.254.2, and BR-DSW2 Vlan254 at 10.65.254.3.
- Advertised networks and passive behavior: 10.65.254.0/24, 10.65.99.0/24, and 10.65.10.0/24 in area 0 with passive-interface default and explicit no passive-interface on transit interfaces (Vlan254 on switches; GigabitEthernet0/0/0 on BR-RTR).

### 2. Root Cause and Resolution
- Duplicate IP on BR-DSW2 Vlan254: Removed conflict on 10.65.254.2 by assigning 10.65.254.3/24 to Vlan254 on BR-DSW2.
- Subnet mask mismatch (/30 vs /24): Standardized BR-DSW1 Vlan254 and BR-RTR GigabitEthernet0/0/0 to 255.255.255.0 (/24) so all OSPF neighbors on the transit segment share 10.65.254.0/24.
- Conflicting static routes on BR-RTR: Removed static routes for 10.65.10.0/24 and 10.65.99.0/24 via 10.65.254.2 so BR-RTR learns both prefixes dynamically via OSPF [110/2] with equal-cost load balancing across 10.65.254.2 and 10.65.254.3.

### 3. Verification
- OSPF neighbor states: Verified FULL adjacencies across BR-RTR (1.1.1.1), BR-DSW1 (2.2.2.2), and BR-DSW2 (3.3.3.3) on Vlan254 / GigabitEthernet0/0/0.
- OSPF routing table: Verified BR-RTR installs O 10.65.10.0/24 [110/2] and O 10.65.99.0/24 [110/2] via 10.65.254.2 and 10.65.254.3.
- Control-plane and data-plane reachability: Verified ping tests across 10.65.254.1, 10.65.254.2, 10.65.254.3, 10.65.99.2, and 10.65.99.3, plus VLAN 99 host ping to 10.65.99.1 (0% loss) and tracert to 10.65.254.1 via 10.65.99.2.
- Configuration persistence: Saved running configurations with write memory across BR-RTR, BR-DSW1, and BR-DSW2.
