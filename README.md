# CCNA 200-301 v1.1 Lab Portfolio (100% Curriculum Coverage)

Repository: zanikastrati/ccna-200-301-lab

## 1. Network Fundamentals
- [Lab 01–02 & Core Topologies](labs/) — Network components, cabling, IPv4/IPv6 addressing & fundamentals
- [Lab 18 — GRE Tunnel, WAN/VPN Concepts & QoS Basics](labs/18-gre-tunnel-wan-qos-basics/README.md)

## 2. Network Access
- [Lab 03 — VLANs & 802.1Q Trunking Foundations](labs/03-vlan-trunk-dtp/README.md)
- [Lab 04 — DTP Modes, Native/Allowed VLANs & Trunk Tuning](labs/03-vlan-trunk-dtp/README.md)
- [Lab 10 — Wireless LAN (WLC, AP & WPA2/WPA3 Security)](labs/10-wireless-lan-wlc-ap/README.md)

## 3. IP Connectivity
- [Lab 18 — Static Routing (IPv4 & IPv6) & Floating Static Routes](labs/21-static-floating-routing/README.md)
- [Lab 18 — IPv6 Routing & Services (OSPFv3, SLAAC/DHCPv6, IPv6 ACLs)](labs/22-ipv6-routing-services/README.md)

## 4. IP Services
- DHCP, NAT/PAT, NTP, Syslog, SNMP, CDP/LLDP & QoS across the lab series and [Lab 18](labs/18-gre-tunnel-wan-qos-basics/README.md)

## 5. Security Fundamentals
- [Lab 18 — Device Hardening, AAA (RADIUS/TACACS+) & WLAN Security](labs/23-device-hardening-aaa-wlan-security/README.md)
- ACLs, Layer 2 security (Port Security, DHCP Snooping, DAI) & VPN security across labs and [Exam Readiness](exam-readiness/README.md)

## 6. Automation & Programmability
- [Lab 18 — Network Programmability, JSON/YAML, REST APIs & Automation](labs/19-network-programmability-apis-automation/README.md)
- [Lab 18 — Cloud Networking, AI/ML in Networking & CCNA 200-301 Readiness](labs/20-cloud-ai-networking-ccna-readiness/README.md)

## Exam Readiness & Architecture Designs
- [CCNA 200-301 Exam Simulation & Common Traps](exam-readiness/README.md)
- [Branch Office Design — 2 Floors, 65 Users](designs/branch-office-2f-65users/README.md)

## Branch-2F — L2 Security & VLAN 99 DHCP

### Topology & Path
- PC-F2-MGMT -> BR-ASW2 (Fa0/6 access VLAN 99, sticky MAC 0090.0C4E.5D86) -> BR-ASW2 (Gig0/2 trunk) -> BR-DSW2 (Fa0/5 trunk) -> BR-DSW1 (SVI Vlan99 10.65.99.2, ip helper-address 10.65.254.1) -> BR-RTR (Gi0/0/0 10.65.254.1, DHCP pool 10.65.99.0/24)

### Changes & Fixes Applied
- Verified 802.1Q trunking (10,20,30,40,50,99,254), STP forwarding on VLAN 99 (Fa0/3, Fa0/5, Gi0/2 on BR-DSW1; Fa0/2 Altn BLK), port-security sticky MAC 0090.0C4E.5D86 on BR-ASW2 Fa0/6, DHCP Snooping, and DAI with trusted uplinks.
- Configured DHCP pool for 10.65.99.0/24 (excluded 10.65.99.1-10.65.99.10, default-router 10.65.99.1, dns-server 8.8.8.8) on BR-RTR and ip helper-address 10.65.254.1 on BR-DSW1 interface Vlan99.
- Verified PC-F2-MGMT lease (10.65.99.12/24, gateway 10.65.99.1, DNS 8.8.8.8), DHCP Snooping binding, DAI statistics, and saved configs with write memory.
