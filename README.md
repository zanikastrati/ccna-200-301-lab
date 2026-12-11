# CCNA 200-301 Lab Portfolio (`ccna-200-301-lab`)

Structured hands-on **Cisco Packet Tracer** notes, conceptual analogies (*tricks*), verification checks, and lab write-ups built around a multi-VLAN enterprise topology (`Edge-Router`, `Dist-Switch-1/2`, `Access Switch-1/2`, `WLC-HQ-01`, `AP-FL1-01`, `Intranet-Server` at `192.168.20.10`, and `Internet-DNS` at `8.8.8.8`).

> **Mobile GitHub Tip:** Tap any lab link in the index below to jump straight to that lab's `README.md`, or open the `labs/` folder to browse all lab directories.

## Quick Concept Tricks (Mental Model)
- **Access vs. Trunk:** Access = single-room key (`1` VLAN for end devices); Trunk = multi-floor corridor (`802.1Q` tagged VLANs between switches/router/AP/WLC).
- **STP & EtherChannel:** STP blocks redundant loops (`Altn BLK` -> `Root FWD`) so broadcasts don't storm; EtherChannel bundles parallel links into one logical pipe (`Po1`).
- **Routing, DHCP & NAT/PAT:** Routing (`OSPF`) is the city GPS; DHCP hands out network IDs (with `ip helper-address` across subnets); NAT/PAT (`overload`) lets internal IPs share an outside IP via ports.
- **Management & Troubleshooting:** DNS (`UDP/TCP 53`) = contacts (`Name -> IP`), NTP (`UDP 123`) = synced clocks, Syslog (`UDP 514`) = centralized event log, SNMP (`UDP 161/162`) = telemetry. Always verify **bottom-up** (`interfaces -> CDP/neighbors -> protocols/ACLs`) and save with `write memory`.

## Labs Index

| Lab | Topic | Folder & Link | Status |
| :--- | :--- | :--- | :--- |
| **Lab 10** | NAT (PAT) & DHCP | [`labs/10-nat-dhcp/README.md`](labs/10-nat-dhcp/README.md) | Documented |
| **Lab 11** | Wireless LAN (WLC & AP Trunking) | [`labs/11-wireless-lan/README.md`](labs/11-wireless-lan/README.md) | Documented |
| **Lab 12** | Network Verification & Troubleshooting | [`labs/12-troubleshooting/README.md`](labs/12-troubleshooting/README.md) | Documented |
| **Lab 13** | Network Management (DNS, NTP, Syslog & SNMP) | [`labs/13-network-management-ntp-syslog-dns/README.md`](labs/13-network-management-ntp-syslog-dns/README.md) | Documented |
| **Lab 14** | DNS Server (Internal vs. External & DHCP Alignment) | [`labs/14-dns-server/README.md`](labs/14-dns-server/README.md) | Added |

## Repository Layout
```text
ccna-200-301-lab/
├── README.md
└── labs/
    ├── 10-nat-dhcp/README.md
    ├── 11-wireless-lan/README.md
    ├── 12-troubleshooting/README.md
    ├── 13-network-management-ntp-syslog-dns/README.md
    └── 14-dns-server/README.md
```