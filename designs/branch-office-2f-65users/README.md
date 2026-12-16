# Branch Office - 2 Floors, 65 Users (branch-office-2f-65users)

## 1. Purpose and Design Rationale
This lab models a two-floor branch office (Branch-2F) supporting 65 users for a CCNA 200-301 portfolio (ccna-200-301-lab).
- Segmentation (65 users across 2 floors): Separates user data (VLAN 10: 10.65.10.0/24), management (VLAN 99: 10.65.99.0/24), and the point-to-point router uplink (VLAN 254: 10.65.254.0/30).
- Hierarchical topology: BR-RTR (ISR4321) edge router, BR-DSW1 and BR-DSW2 (3560-24PS) Layer 3 distribution switches for inter-VLAN routing, and BR-ASW1 and BR-ASW2 (2960-24TT) access switches.
- Troubleshooting realism: Documents enable password lockout recovery, cable/port mapping fixes, Native VLAN mismatch resolution (254 vs 1), and end-to-end reachability tests.

## 2. Topology, Devices, and Links
- Edge Router: BR-RTR (Cisco ISR4321)
- Distribution Switches: BR-DSW1 (Cisco 3560-24PS), BR-DSW2 (Cisco 3560-24PS)
- Access Switches: BR-ASW1 (Cisco 2960-24TT), BR-ASW2 (Cisco 2960-24TT)
- Endpoints: PC-F1-DATA (10.65.10.11), PC-F1-MGMT (10.65.99.11), PC-F2-DATA, PC-F2-MGMT
- Router-to-Distribution Uplink: BR-RTR Gig0/0/0 <-> BR-DSW1 Gig0/1 (access in VLAN 254, 10.65.254.0/30)
- Distribution-to-Distribution Links: BR-DSW1 <-> BR-DSW2 (Gig0/2 <-> Gig0/2 and Fa0/2 <-> Fa0/3)
- Distribution-to-Access Links: BR-DSW1 Fa0/3 <-> BR-ASW1 Gig0/1; BR-DSW1 Fa0/5 <-> BR-ASW2 Gig0/1; BR-DSW2 Fa0/4 / Fa0/5 <-> access switches per floor cabling
- Access-to-Endpoint Links: BR-ASW1 Fa0/1 -> PC-F1-DATA, Fa0/6 -> PC-F1-MGMT; BR-ASW2 Fa0/1 -> PC-F2-DATA, Fa0/6 -> PC-F2-MGMT

## 3. IP Addressing and VLAN Plan
- VLAN 10 (Data): 10.65.10.0/24 (255.255.255.0) | BR-DSW1 SVI: 10.65.10.1 | PC-F1-DATA: 10.65.10.11
- VLAN 99 (Management): 10.65.99.0/24 (255.255.255.0) | BR-DSW1 SVI: 10.65.99.1 | PC-F1-MGMT: 10.65.99.11
- VLAN 254 (Router Uplink): 10.65.254.0/30 (255.255.255.252) | BR-RTR Gig0/0/0: 10.65.254.1 | BR-DSW1 Vlan254: 10.65.254.2

## 4. Device Configurations
### BR-RTR (ISR4321)
  enable
  configure terminal
  hostname BR-RTR
  no ip domain-lookup
  enable secret BrRtr#2026
  username admin privilege 15 secret BrRtrAdmin#2026
  ip domain-name branch2f.local
  crypto key generate rsa modulus 2048
  ip ssh version 2
  line vty 0 4
   login local
   transport input ssh
   exit
  interface GigabitEthernet0/0/0
   ip address 10.65.254.1 255.255.255.252
   no shutdown
   exit
  ip route 10.65.10.0 255.255.255.0 10.65.254.2
  ip route 10.65.99.0 255.255.255.0 10.65.254.2
  end
  write memory

### BR-DSW1 (3560-24PS)
  enable
  configure terminal
  ip routing
  vlan 254
   name RTR-Uplink
   exit
  interface GigabitEthernet0/1
   switchport mode access
   switchport access vlan 254
   no shutdown
   exit
  interface Vlan254
   ip address 10.65.254.2 255.255.255.252
   no shutdown
   exit
  ip route 0.0.0.0 0.0.0.0 10.65.254.1
  end
  write memory

### BR-DSW2 (3560-24PS)
  enable
  configure terminal
  ip routing
  vlan 254
   name RTR-Uplink
   exit
  ip route 0.0.0.0 0.0.0.0 10.65.254.1
  end
  write memory

### Endpoints (Floor 1)
- PC-F1-DATA: IPv4 10.65.10.11 | Mask 255.255.255.0 | Gateway 10.65.10.1
- PC-F1-MGMT: IPv4 10.65.99.11 | Mask 255.255.255.0 | Gateway 10.65.99.1

## 5. Root Cause and Resolution
- Enable password lockout on BR-RTR: Resolved after reboot password mismatch by resetting/reconfiguring BR-RTR, setting enable secret and local admin credentials, and reapplying static routes for 10.65.10.0/24 and 10.65.99.0/24 via 10.65.254.2.
- Uplink cabling and Native VLAN mismatch (0/5 ping): Fixed missing neighbor visibility on BR-RTR Gig0/0/0 and resolved %CDP-4-NATIVE_VLAN_MISMATCH (254 vs 1) by cabling BR-RTR Gig0/0/0 to BR-DSW1 Gig0/1, configuring Gig0/1 as access VLAN 254, bringing up Vlan254 (10.65.254.2/30), and setting default route 0.0.0.0/0 -> 10.65.254.1.

## 6. Verification
- BR-RTR -> 10.65.254.2: 100% (5/5)
- BR-RTR -> 10.65.10.11: 100% (5/5)
- BR-RTR -> 10.65.99.11: 100% (5/5)
- PC-F1-DATA -> 10.65.254.1: 0% loss (4/4)
- PC-F1-DATA -> 10.65.99.11: 0% loss (4/4)
