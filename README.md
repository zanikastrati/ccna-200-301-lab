# CCNA 200-301 Lab Portfolio (`ccna-200-301-lab`)

Structured **Cisco Packet Tracer** lab notes, conceptual analogies (*tricks*), CLI verification workflows, and lab write-ups built around an enterprise lab topology (`Edge-Router`, `Dist-Switch-1/2`, `Access Switch-1/2`, `WLC-HQ-01`, `AP-FL1-01`, `Intranet-Server` at `192.168.20.10`, and `Internet-DNS` at `8.8.8.8`).

> **Mobile GitHub Tip:** Tap any link in **Labs Index (Lab 01 – Lab 14)** below to jump directly to that lab folder/file, or open `labs/` to browse all directories.

---

## Core Mental Models & Tricks

| Domain | Practical Trick | Core Rule |
| :--- | :--- | :--- |
| **Access vs. Trunk** | **Access** = single-room key (`1` VLAN for end devices); **Trunk** = multi-floor corridor (`802.1Q` tagged VLANs across switches/router/AP/WLC). | Keep end hosts untagged on one VLAN; carry multiple VLANs on trunks with matching native VLANs. |
| **STP & EtherChannel** | **STP** = traffic police blocking loop paths (`Altn BLK` -> `Root FWD`); **EtherChannel** = bundling parallel pipes into one logical link (`Po1`). | Prevent broadcast storms while keeping redundancy and link aggregation. |
| **Routing, DHCP & NAT/PAT** | **Routing (`OSPF`)** = city GPS; **DHCP** = front-desk ID pass (`ip helper-address` across subnets); **NAT/PAT (`overload`)** = switchboard sharing a public IP via ports. | Route between subnets, deliver IP/gateway/DNS parameters, and translate internal IPs to outside NAT. |
| **Management & Troubleshooting** | **DNS (`UDP/TCP 53`)** = contacts (`Name -> IP`), **NTP (`UDP 123`)** = synced clocks, **Syslog (`UDP 514`)** = centralized logs, **SNMP (`UDP 161/162`)** = telemetry. | Troubleshoot **bottom-up** (`interfaces -> CDP/neighbors -> protocols/ACLs`) and save with `write memory`. |

---

## Labs Index (Lab 01 – Lab 14)

| Lab | Topic | Link | Status |
| :--- | :--- | :--- | :--- |
| **Lab 01** | IPv6 Fundamentals | [`labs/01-ipv6-fundamentals`](labs/01-ipv6-fundamentals) | In Repository |
| **Lab 02** | Device Basics | [`labs/02-device-basics`](labs/02-device-basics) | In Repository |
| **Lab 03** | VLAN, Trunk & DTP | [`labs/03-vlan-trunk-dtp`](labs/03-vlan-trunk-dtp) | In Repository |
| **Lab 04** | VLAN, Trunk & DTP *(duplicate folder name in `labs/`)* | [`labs/04-vlan-trunk-dtp`](labs/04-vlan-trunk-dtp) | In Repository |
| **Lab 05** | STP / RSTP | [`labs/05-stp-rstp`](labs/05-stp-rstp) | In Repository |
| **Lab 06** | EtherChannel / LACP | [`labs/06-etherchannel-lacp`](labs/06-etherchannel-lacp) | In Repository |
| **Lab 07** | HSRP | [`labs/07-hsrp`](labs/07-hsrp) | In Repository |
| **Lab 08** | OSPF | [`labs/08-ospf`](labs/08-ospf) | In Repository |
| **Lab 09** | ACLs | [`labs/09-acls`](labs/09-acls) | In Repository |
| **Lab 10** | NAT (PAT) & DHCP | [`labs/10-nat-dhcp/README.md`](labs/10-nat-dhcp/README.md) | Documented |
| **Lab 11** | Wireless LAN (WLC & AP Trunking) | [`labs/11-wireless-lan-wlc-ap/README.md`](labs/11-wireless-lan-wlc-ap/README.md) | Documented |
| **Lab 12** | Network Verification & Troubleshooting | [`labs/12-network-verification-troubleshooting/README.md`](labs/12-network-verification-troubleshooting/README.md) | Documented |
| **Lab 13** | Network Management (DNS, NTP, Syslog & SNMP) | [`labs/13-network-management-ntp-syslog-dns/README.md`](labs/13-network-management-ntp-syslog-dns/README.md) | Documented |
| **Lab 14** | DNS Server (Internal vs. External & DHCP Alignment) | [`labs/14-dns-server/README.md`](labs/14-dns-server/README.md) | Added |

---

## Repository Structure
```text
ccna-200-301-lab/
├── README.md
└── labs/
    ├── 01-ipv6-fundamentals/
    ├── 02-device-basics/
    ├── 03-vlan-trunk-dtp/
    ├── 04-vlan-trunk-dtp/
    ├── 05-stp-rstp/
    ├── 06-etherchannel-lacp/
    ├── 07-hsrp/
    ├── 08-ospf/
    ├── 09-acls/
    ├── 10-nat-dhcp/
    ├── 11-wireless-lan-wlc-ap/
    ├── 12-network-verification-troubleshooting/
    ├── 13-network-management-ntp-syslog-dns/
    └── 14-dns-server/
```