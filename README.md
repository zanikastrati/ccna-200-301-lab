# CCNA 200-301 v1.1 — Packet Tracer Lab Portfolio

Hands-on CCNA labs built step by step in Cisco Packet Tracer on a growing enterprise topology (Edge-Router, two distribution switches, access switches, WLC and AP, servers). Each lab explains the problem it solves, the theory, why each design decision was made, the configuration, verification output, issues encountered and exam takeaways.

All device credentials shown in these labs belong to an isolated Packet Tracer simulation, not to real systems.

## Topology

![Lab topology](topology/topology.png)

Details: [topology/topology-overview.md](topology/topology-overview.md)

## Labs by exam domain

Labs are numbered in the order they were built, and each one builds on the previous topology.

### 1. Network Fundamentals (20%)

| Lab | Topic |
| :--- | :--- |
| [Lab 01](labs/01-ipv6-fundamentals/) | IPv6 fundamentals |
| [Lab 02](labs/02-device-basics/) | Device basics: initial router and switch configuration |

### 2. Network Access (20%)

| Lab | Topic |
| :--- | :--- |
| [Lab 03](labs/03-vlan-trunk-dtp/) | VLANs, 802.1Q trunking and DTP |
| [Lab 04](labs/04-stp-rstp/) | STP / Rapid PVST+ (RSTP) |
| [Lab 05](labs/05-etherchannel-lacp/) | EtherChannel (LACP) |
| [Lab 10](labs/10-wireless-lan-wlc-ap/) | Wireless LAN: WLC and AP trunking, WPA2/WPA3 |
| [Lab 17](labs/17-cdp-lldp-snmp/) | CDP, LLDP and SNMP |

### 3. IP Connectivity (25%)

| Lab | Topic |
| :--- | :--- |
| [Lab 06](labs/06-hsrp/) | First hop redundancy (HSRP) |
| [Lab 07](labs/07-ospf/) | OSPF single area 0 |
| [Lab 21](labs/21-static-floating-routing/) | Static routing (IPv4 and IPv6) and floating static routes |
| [Lab 22](labs/22-ipv6-routing-services/) | IPv6 routing and services: OSPFv3, SLAAC/DHCPv6, IPv6 ACLs |

### 4. IP Services (10%)

| Lab | Topic |
| :--- | :--- |
| [Lab 09](labs/09-nat-dhcp/) | NAT (PAT) and DHCP |
| [Lab 12](labs/12-network-management-ntp-syslog-dns/) | Network management: DNS, NTP, Syslog and SNMP |
| [Lab 13](labs/13-dns-server/) | DNS server: internal vs. external resolution |
| [Lab 16](labs/16-ntp-syslog/) | NTP time synchronization and Syslog logging |
| [Lab 18](labs/18-gre-tunnel-wan-qos-basics/) | GRE tunnel, WAN/VPN concepts and QoS basics |

### 5. Security Fundamentals (15%)

| Lab | Topic |
| :--- | :--- |
| [Lab 08](labs/08-acls/) | Access control lists (ACLs) |
| [Lab 14](labs/14-security-acls/) | Network security fundamentals and ACLs |
| [Lab 15](labs/15-layer2-security/) | Layer 2 security: port security, DHCP snooping, DAI |
| [Lab 23](labs/23-device-hardening-aaa-wlan-security/) | Device hardening, AAA (RADIUS/TACACS+) and WLAN security |

### 6. Automation and Programmability (10%)

| Lab | Topic |
| :--- | :--- |
| [Lab 19](labs/19-network-programmability-apis-automation/) | Network programmability: JSON/YAML, REST APIs and automation |
| [Lab 20](labs/20-cloud-ai-networking-ccna-readiness/) | Cloud networking, AI/ML in networking and CCNA readiness |

## Troubleshooting, capstones and designs

| Item | Topic |
| :--- | :--- |
| [Lab 11](labs/11-network-verification-troubleshooting/) | Network verification and troubleshooting workflow |
| [Lab 24](labs/24-branch-network-segmentation/) | Branch network segmentation: NAT, DHCP, guest ACL |
| [Branch office design](designs/branch-office-2f-65users/README.md) | Two floors, 65 users: HSRP, STP, SSH, port security, guest isolation |
| [Exam readiness](exam-readiness/README.md) | CCNA 200-301 exam simulation and common traps |

## Repository layout

- `labs/`: numbered labs, one folder per lab with its own README
- `designs/`: larger design documents that combine several topics
- `exam-readiness/`: exam practice and common traps
- `topology/`: topology diagram and overview