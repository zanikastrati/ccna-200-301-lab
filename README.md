# CCNA 200-301 Lab Portfolio (`ccna-200-301-lab`)

Hands-on **Cisco Packet Tracer** network engineering lab portfolio covering switching, VLANs/trunking, STP/RSTP, LACP EtherChannel, HSRP, OSPF, ACLs, NAT/PAT, DHCP, Wireless LAN (WLC & AP), network management (DNS, NTP, Syslog, SNMP), and split-resolution DNS behavior.

> **Direct Lab Navigation:** Every link in the **Labs Index** points straight to the lab markdown file (`notes.md` or `README.md`) for instant reading on desktop and GitHub Mobile.

---

## Enterprise Lab Topology

```mermaid
flowchart TD
    EXT["Internet-DNS<br/>8.8.8.8 (External)"]
    EDGE["Edge-Router<br/>OSPF / NAT / ACLs"]
    DSW1["Dist-Switch-1<br/>HSRP / LACP / STP"]
    DSW2["Dist-Switch-2<br/>HSRP / LACP / STP"]
    ASW1["Access-Switch-1<br/>Access / 802.1Q Trunk"]
    ASW2["Access-Switch-2<br/>Access / 802.1Q Trunk"]
    PCIT["PC-IT<br/>.16 (GW .1)"]
    SRV["Intranet-Server<br/>192.168.20.10 (DNS + DHCP)"]
    WLC["WLC-HQ-01<br/>(CAPWAP)"]
    AP1["AP-FL1-01"]
    GUEST["PC-GUEST<br/>(Isolated)"]

    EXT --- EDGE
    EDGE --- DSW1
    EDGE --- DSW2
    DSW1 <--> DSW2
    DSW1 --- ASW1
    DSW2 --- ASW2
    ASW1 --- PCIT
    ASW1 --- SRV
    ASW2 --- WLC
    ASW2 --- GUEST
    WLC --- AP1
```

### Topology Nodes & Addressing Reference
| Device / Host | Role & Key Parameters | Notes |
| :--- | :--- | :--- |
| `Internet-DNS` | `8.8.8.8` (External DNS) | Resolves external names such as `cisco.com`. |
| `Edge-Router` | Routing (`OSPF`), `NAT/PAT`, `ACLs` | Connects internal enterprise subnets to the outside/NAT edge. |
| `Dist-Switch-1` & `2` | `HSRP`, `LACP` EtherChannel, `STP/RSTP` | Redundant distribution layer with loop prevention and link aggregation. |
| `Access-Switch-1` & `2` | Access VLANs & `802.1Q` Trunks | Connects endpoints, server, wireless controller, and guest traffic. |
| `Intranet-Server` | `192.168.20.10` (GW `192.168.20.1`) | Hosts internal/external DNS records (`intranet.kompania.local`, `cisco.com`) and DHCP pools. |
| `PC-IT` | `192.168.20.16/24` (GW `192.168.20.1`) | Verified via `ipconfig /all`, `nslookup`, and `ping`. |
| `WLC-HQ-01` & `AP-FL1-01` | Wireless LAN Controller & Access Point | CAPWAP management and trunked wireless VLANs. |
| `PC-GUEST` | Isolated Guest Host | Kept separated from internal corporate resources. |

> **Topology Screenshots (`topology/`):** Export Packet Tracer screenshots into `topology/` and embed them here (for example `![Enterprise Topology](topology/enterprise-topology.png)`).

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