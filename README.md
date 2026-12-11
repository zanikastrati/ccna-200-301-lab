# CCNA 200-301 Lab Portfolio (ccna-200-301-lab)

Hands-on **Cisco Packet Tracer** engineering notes, mental-model analogies (*tricks*), CLI verification workflows, and lab write-ups built around a multi-VLAN enterprise topology (Edge-Router, Dist-Switch-1/2, Access Switch-1/2, WLC-HQ-01, AP-FL1-01, Intranet-Server at 192.168.20.10, and Internet-DNS at 8.8.8.8).

> **Direct File Links:** Every link in **Labs Index (Lab 01 – Lab 14)** points directly to that lab's markdown file (README.md or 
otes.md) so one tap opens the notes immediately.

---

## Core Mental Models & Tricks

| Domain | Practical Trick | Engineering Rule |
| :--- | :--- | :--- |
| **Access vs. Trunk** | **Access** = single-room key (1 VLAN for end devices); **Trunk** = multi-floor corridor (802.1Q tagged VLANs across switches/router/AP/WLC). | End hosts stay untagged on one VLAN; trunks carry multiple VLANs with matching native VLANs. |
| **STP & EtherChannel** | **STP** = traffic police blocking loop paths (Altn BLK -> Root FWD); **EtherChannel** = bundling parallel pipes into one logical bundle (Po1). | Prevent broadcast storms while keeping redundancy and aggregated bandwidth. |
| **Routing, DHCP & NAT/PAT** | **Routing (OSPF)** = city GPS; **DHCP** = front-desk ID pass (ip helper-address across subnets); **NAT/PAT (overload)** = switchboard sharing a public IP via ports. | Route between subnets, assign IP/gateway/DNS parameters, and translate private IPs to outside NAT. |
| **Management & DNS** | **DNS (UDP/TCP 53)** = contacts (Name -> IP), **NTP (UDP 123)** = synced clocks, **Syslog (UDP 514)** = centralized logs, **SNMP (UDP 161/162)** = telemetry. | Always check the active DNS server (ipconfig /all) and separate internal vs. external resolution. |
| **Troubleshooting** | **Bottom-Up** = start at physical/interface state and work up (interfaces -> CDP/neighbors -> routing/NAT/ACLs). | Verify layer by layer, test with real traffic, and save configs with write memory. |

---

## Labs Index (Lab 01 – Lab 14)

| Lab | Topic | Direct File Link |
| :--- | :--- | :--- |
| **Lab 01** | IPv6 Fundamentals | [labs/01-ipv6-fundamentals/notes.md](labs/01-ipv6-fundamentals/notes.md) |
| **Lab 02** | Device Basics | [labs/02-device-basics/notes.md](labs/02-device-basics/notes.md) |
| **Lab 03** | VLAN, Trunk & DTP | [labs/03-vlan-trunk-dtp/notes.md](labs/03-vlan-trunk-dtp/notes.md) |
| **Lab 04** | VLAN, Trunk & DTP *(duplicate folder in labs/)* | [labs/04-vlan-trunk-dtp/notes.md](labs/04-vlan-trunk-dtp/notes.md) |
| **Lab 05** | STP / RSTP | [labs/05-stp-rstp/notes.md](labs/05-stp-rstp/notes.md) |
| **Lab 06** | EtherChannel / LACP | [labs/06-etherchannel-lacp/notes.md](labs/06-etherchannel-lacp/notes.md) |
| **Lab 07** | HSRP | [labs/07-hsrp/notes.md](labs/07-hsrp/notes.md) |
| **Lab 08** | OSPF | [labs/08-ospf/notes.md](labs/08-ospf/notes.md) |
| **Lab 09** | ACLs | [labs/09-acls/notes.md](labs/09-acls/notes.md) |
| **Lab 10** | NAT (PAT) & DHCP | [labs/10-nat-dhcp/notes.md](labs/10-nat-dhcp/notes.md) |
| **Lab 11** | Wireless LAN (WLC & AP Trunking) | [labs/11-wireless-lan-wlc-ap/notes.md](labs/11-wireless-lan-wlc-ap/notes.md) |
| **Lab 12** | Network Verification & Troubleshooting | [labs/12-network-verification-troubleshooting/notes.md](labs/12-network-verification-troubleshooting/notes.md) |
| **Lab 13** | Network Management (DNS, NTP, Syslog & SNMP) | [labs/13-network-management-ntp-syslog-dns/notes.md](labs/13-network-management-ntp-syslog-dns/notes.md) |
| **Lab 14** | DNS Server (Internal vs. External & DHCP Alignment) | [labs/14-dns-server/README.md](labs/14-dns-server/README.md) |