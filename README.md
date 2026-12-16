# CCNA 200-301 Lab Portfolio (`ccna-200-301-lab`)

Hands-on **Cisco Packet Tracer** network engineering lab portfolio covering switching, VLANs/trunking, STP/RSTP, LACP EtherChannel, HSRP, OSPF, ACLs, NAT/PAT, DHCP, Wireless LAN (WLC & AP), network management (DNS, NTP, Syslog, SNMP), and split-resolution DNS behavior.

> **Direct Lab Navigation:** Every link in the **Labs Index** points straight to the lab markdown file (`notes.md` or `README.md`) for instant reading on desktop and GitHub Mobile.

---

## Enterprise Lab Topology

![Enterprise Lab Topology](topology/topology.png)

Full port, VLAN, LACP, RSTP, and addressing breakdown is maintained in [`topology/topology-overview.md`](topology/topology-overview.md). Whenever new devices or subnets are added in upcoming labs, both the lab notes and the topology documentation are updated together.

### Topology Devices & Segments
| Device / Host | Model / Type | Role & Connections |
| :--- | :--- | :--- |
| `Internet-DNS` | `Server-PT` | External DNS (`8.8.8.8`) connected to `Edge-Router`. |
| `Edge-Router` | `Cisco 2911` | Edge routing, NAT/PAT, and security policies between external and distribution/core links. |
| `Dist-Switch-1` & `Dist-Switch-2` | `Cisco 3560-24PS` | Layer 3/2 distribution switches with redundant links, LACP/EtherChannel, HSRP, and STP loop blocking. |
| `WLC-HQ-01` | `WLC-2504` | Wireless LAN Controller connected to `Dist-Switch-1`. |
| `Access Switch-1` | `2960-24TT` | Connects to `Dist-Switch-1` (and redundant path to `Dist-Switch-2`), `AP-FL1-01`, `PC STAFF`, `PC IT`, `Intranet-Server`, and `PC GUEST`. |
| `Access-Switch-2` | `2960-24TT` | Connects to `Dist-Switch-1` and `Dist-Switch-2`, serving `PC-HR` and `PC-SALES`. |
| `AP-FL1-01` | `LAP-PT` | Lightweight AP connected to `Access Switch-1`, serving wireless `Laptop-WiFi-Test` and `Smartphone0`. |
| `Intranet-Server` | `Server-PT` | Internal server (`192.168.20.10`) on `Access Switch-1` providing internal/split DNS and DHCP services. |
| Endpoints | `PC-PT` / `Laptop-PT` / `SMARTPHONE-PT` | `PC STAFF`, `PC IT`, `PC GUEST` on `Access Switch-1`; `PC-HR`, `PC-SALES` on `Access-Switch-2`; `Laptop-WiFi-Test` and `Smartphone0` over Wi-Fi. |

---

## Core Mental Models & Tricks

### 1. Switching, VLANs & 802.1Q Trunking
* **Mental Trick:** An **Access port** is a *single-room key* (carries untagged frames for **one** VLAN to an end host); a **Trunk port** is a *multi-floor corridor* (uses **802.1Q** tags to carry **multiple** VLANs between switches, routers, APs, and WLCs).
* **Watch-Out:** Mismatched **Native VLANs** or unconfigured trunk modes can cause VLAN mismatches or unexpected link states.
* **Verify:** `show vlan brief`, `show interfaces trunk`, `show interfaces <if> switchport`.

### 2. Redundancy: STP / RSTP & LACP EtherChannel
* **Mental Trick:** **STP/RSTP** is *traffic control* that blocks redundant paths (`Altn BLK`) so broadcast frames do not loop forever; **EtherChannel (`LACP`)** bundles *parallel pipes into one logical bundle* (`Port-channel`) for higher throughput and resilience.
* **Watch-Out:** Keep speed/duplex, allowed/native VLANs, and bundle modes aligned across member interfaces.
* **Verify:** `show spanning-tree`, `show etherchannel summary`, `show interfaces port-channel <n>`.

### 3. First-Hop Redundancy (HSRP) & Dynamic Routing (OSPF)
* **Mental Trick:** **HSRP** gives hosts a *single virtual front door* (`VIP` with Active/Standby routers) while **OSPF** acts as the *live city GPS* exchanging link-state routes (`Area 0`).
* **Watch-Out:** OSPF neighbor adjacencies fail when **Hello/Dead timers**, **Area ID**, **subnet mask/network type**, or **authentication** do not match.
* **Verify:** `show standby brief`, `show ip ospf neighbor`, `show ip route ospf`.

### 4. Traffic Control: ACLs, NAT/PAT & DHCP
* **Mental Trick:** **ACLs** are *building security rules* (evaluated top-down with an implicit `deny all` at the end); **NAT/PAT (`overload`)** is a *company switchboard* translating internal private IPs to an outside IP using ports; **DHCP** is the *front-desk onboarding pass* (using `ip helper-address` when the DHCP server sits in another subnet).
* **Watch-Out:** Place **Standard ACLs** close to the *destination* and **Extended ACLs** close to the *source*; DNS resolution alone does not bypass routing, NAT, or ACL filtering.
* **Verify:** `show access-lists`, `show ip nat translations`, `show ip dhcp binding`.

### 5. Network Management, DNS & Bottom-Up Troubleshooting
* **Mental Trick:** **DNS (`UDP/TCP 53`)** = *contacts list* (`Name -> IP`), **NTP (`UDP 123`)** = *synchronized wall clocks* for accurate logs, **Syslog (`UDP 514`)** = *centralized security/event diary*, **SNMP (`UDP 161/162`)** = *device health telemetry*.
* **Split-DNS & Client Behavior:** A client queries whichever **DNS Server** IP it actually receives or has configured (`ipconfig /all`). Internal names like `intranet.kompania.local` (`192.168.20.10`) resolve where configured, while external DNS (`8.8.8.8`) handles public names (`cisco.com`) and isolates internal names from guest/external queries.
* **Bottom-Up Rule:** Always troubleshoot from the bottom up (`physical/interface up-up` -> `CDP/neighbors/L2` -> `IP/routing/NAT/DNS/ACLs`) and save working configs with `write memory` / `copy running-config startup-config`.
* **Verify:** `ipconfig /all`, `nslookup <name>`, `ping <host>`, `show cdp neighbors`, `show ip interface brief`.

---

## Common Cisco CLI Shortcuts & Quick Reference

| CLI Shortcut | Full Command | Context / Purpose |
| :--- | :--- | :--- |
| `en` | `enable` | Moves from User EXEC (`>`) to Privileged EXEC (`#`). |
| `conf t` | `configure terminal` | Enters Global Configuration mode (`(config)#`). |
| `ser pass` | `service password-encryption` | Encrypts plain-text (`type 0`) passwords in configuration (`type 7`). |
| `int <if>` | `interface <interface>` | Enters configuration mode for a physical port, SVI (`Vlan<id>`), or `Port-channel`. |
| `ip add <ip> <mask>` | `ip address <ip> <mask>` | Assigns an IPv4 address and subnet mask to an interface or SVI. |
| `no sh` | `no shutdown` | Enables an administratively disabled interface or SVI. |
| `do <cmd>` | Runs a `#`-level command from `(config)` | Executes `show` or `write` commands without exiting configuration mode. |
| `wr` | `write memory` | Saves `running-config` (RAM) to `startup-config` (NVRAM). |
| `sh ip int br` | `show ip interface brief` | Quickly checks `up/up` status and IP addresses across interfaces. |
| `sh access-lists` | `show access-lists` | Displays configured ACL entries and packet `match` counters. |
| `sh run \| sec <txt>` | `show running-config \| section <txt>` | Filters specific configuration blocks (e.g., `line vty` or `access-list`). |
---

## Labs Index (Lab 01 – Lab 14)

| # | Lab Topic | Direct File |
| :---: | :--- | :--- |
| **01** | IPv6 Fundamentals | [labs/01-ipv6-fundamentals/notes.md](labs/01-ipv6-fundamentals/notes.md) |
| **02** | Device Basics | [labs/02-device-basics/notes.md](labs/02-device-basics/notes.md) |
| **03** | VLAN, Trunk & DTP | [labs/03-vlan-trunk-dtp/notes.md](labs/03-vlan-trunk-dtp/notes.md) |
| **04** | VLAN, Trunk & DTP *(duplicate folder in `labs/`)* | [labs/04-vlan-trunk-dtp/notes.md](labs/04-vlan-trunk-dtp/notes.md) |
| **05** | STP / RSTP | [labs/05-stp-rstp/notes.md](labs/05-stp-rstp/notes.md) |
| **06** | EtherChannel / LACP | [labs/06-etherchannel-lacp/notes.md](labs/06-etherchannel-lacp/notes.md) |
| **07** | HSRP | [labs/07-hsrp/notes.md](labs/07-hsrp/notes.md) |
| **08** | OSPF | [labs/08-ospf/notes.md](labs/08-ospf/notes.md) |
| **09** | ACLs | [labs/09-acls/notes.md](labs/09-acls/notes.md) |
| **10** | NAT (PAT) & DHCP | [labs/10-nat-dhcp/notes.md](labs/10-nat-dhcp/notes.md) |
| **11** | Wireless LAN (WLC & AP Trunking) | [labs/11-wireless-lan-wlc-ap/notes.md](labs/11-wireless-lan-wlc-ap/notes.md) |
| **12** | Network Verification & Troubleshooting | [labs/12-network-verification-troubleshooting/notes.md](labs/12-network-verification-troubleshooting/notes.md) |
| **13** | Network Management (DNS, NTP, Syslog & SNMP) | [labs/13-network-management-ntp-syslog-dns/notes.md](labs/13-network-management-ntp-syslog-dns/notes.md) |
| **14** | DNS Server (Internal vs. External & DHCP Alignment) | [labs/14-dns-server/README.md](labs/14-dns-server/README.md) |
| **15** | Network Security Fundamentals & ACLs | [labs/15-security-acls/README.md](labs/15-security-acls/README.md) |
| **16** | Layer 2 Security (Port Security, DHCP Snooping & DAI) | [labs/16-layer2-security/README.md](labs/16-layer2-security/README.md) |
| **17** | NTP Time Synchronization & Syslog Logging | [labs/17-ntp-syslog/README.md](labs/17-ntp-syslog/README.md) |
| **18** | CDP, LLDP & SNMP Neighbor Discovery and Monitoring | [labs/18-cdp-lldp-snmp/README.md](labs/18-cdp-lldp-snmp/README.md) |
| **19** | GRE Tunnel, WAN/VPN Concepts & QoS Basics | [labs/19-gre-tunnel-wan-qos-basics/README.md](labs/19-gre-tunnel-wan-qos-basics/README.md) |
| **20** | Network Programmability, JSON/YAML, REST APIs & Automation | [labs/20-network-programmability-apis-automation/README.md](labs/20-network-programmability-apis-automation/README.md) |
| **21** | Cloud Networking, AI/ML in Networking & CCNA 200-301 Readiness | [labs/21-cloud-ai-networking-ccna-readiness/README.md](labs/21-cloud-ai-networking-ccna-readiness/README.md) |

## Reference Material
- [CCNA 200-301 Exam Simulation & Common Traps](exam-readiness/README.md)
