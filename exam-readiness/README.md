# CCNA 200-301 v1.1 — Exam Simulation & Common Traps

## Core Simulation Questions & Answers (5/5 Verified)
- Q1 (GRE Tunnel & WAN Security): B — GRE encapsulates over IP without encryption; pair with IPsec over untrusted WAN links.
- Q2 (QoS Pipeline): B — Classification and Marking (ACLs, class-maps, DSCP) identify and mark priority traffic such as VoIP before queuing/shaping/policing.
- Q3 (802.1Q Trunking): B — Mismatched Native VLANs on a trunk trigger warnings and risk misdirecting untagged frames.
- Q4 (REST APIs): C — HTTP GET retrieves data without altering state; 200 OK indicates success.
- Q5 (Cloud & AI/ML in Networking): B — AI/ML analyzes telemetry, logs, and baselines for anomaly detection and faster troubleshooting alongside core networking.

## Additional Exam Simulation Questions
- Q6 (Floating Static Route): To make a static route act as a backup to OSPF (AD 110), configure a higher Administrative Distance (e.g., 125) on the floating static route.
- Q7 (HSRP Preemption): Without standby preempt, a higher-priority router returning after a failure will not automatically reclaim Active role from the current Active router.
- Q8 (DHCP Snooping & DAI): DHCP Snooping distinguishes trusted vs. untrusted ports against rogue DHCP servers; DAI validates ARP packets against the DHCP snooping binding table and requires trusted uplinks/trunks.
- Q9 (TACACS+ vs RADIUS): TACACS+ uses TCP (port 49) with full packet encryption and granular command/exec authorization; RADIUS uses UDP (1812/1813) and is standard for 802.1X/WLAN/access.
- Q10 (WPA3 vs WPA2): WPA3 replaces PSK with SAE for stronger password exchange security alongside AES/CCMP and management frame protection.

## High-Frequency CCNA 200-301 Traps
- STP & LACP: Never enable Portfast on switch-to-switch links; keep speed, duplex, mode, allowed VLANs, and native VLAN aligned across LACP members.
- OSPF: Mismatched Hello/Dead timers, Area ID, subnet mask, or authentication block Full adjacency.
- ACLs: Evaluated top-down with first-match and implicit deny all at the end; Standard near destination, Extended near source.
- NAT/PAT: Double-check inside/outside interfaces and matching ACLs; ip helper-address sits on the gateway interface/SVI.
- IPv6 & Wireless: IPv6 uses NDP/ICMPv6 (no ARP) and fe80::/10 link-local; 2.4 GHz uses non-overlapping channels 1, 6, 11 (20 MHz) vs. 5 GHz higher throughput/shorter range.
- Automation, Cloud & AI: YAML uses spaces (no tabs); Northbound vs. Southbound APIs; AI/ML assists telemetry and anomaly detection without replacing core networking fundamentals.

## Pyetje Shtesë Simuluese (CCNA 200-301 v1.1)

### Pyetja 1 — STP & PortFast
Një administrator aktivizon `spanning-tree portfast` në një ndërfaqe trunk mes `SW1` dhe `SW2` për të shpejtuar konvergjencën. Cili është rreziku kryesor?
- **Përgjigje e saktë:** Rritet rreziku për loop të Layer 2 dhe broadcast storm nëse nuk ka mbrojtje përkatëse, sepse ndërfaqja kalon menjëherë në gjendjen *Forwarding* pa pritur timer-at standardë të STP-së. PortFast përdoret vetëm për portet access të hosteve.

### Pyetja 2 — OSPF Neighbor Stuck
Dy router-a OSPF në të njëjtin subnet dhe Area 0 nuk kalojnë në gjendjen `FULL` dhe mbeten të bllokuar në `EXSTART/EXCHANGE`. Cili është shkaku më i mundshëm?
- **Përgjigje e saktë:** Mosmarrëveshje e **MTU** në ndërfaqet e lidhura (p.sh. MTU e konfiguruar ndryshe në njërën anë). Kontrollo me `show ip ospf interface`.

### Pyetja 3 — DHCP në VLAN të ndryshëm
Hostet në `VLAN 20` (192.168.20.0/24) nuk marrin adresë IP nga një DHCP server që ndodhet në `VLAN 99` (192.168.99.10). Çfarë duhet konfiguruar në SVI/router-in e `VLAN 20`?
- **Përgjigje e saktë:** `ip helper-address 192.168.99.10` në ndërfaqen e `VLAN 20`, pasi router-at nuk e përcjellin me broadcast kërkesën DHCP jashtë subnet-it lokal.

### Pyetja 4 — IPv6 Routing
Një host IPv6 ka adresë globale dhe default gateway link-local (`fe80::1`), por router-i nuk dërgon Router Advertisements dhe nuk bën routing mes subneteve IPv6. Çfarë komande mungon zakonisht në router?
- **Përgjigje e saktë:** `ipv6 unicast-routing` në *global configuration mode*.
