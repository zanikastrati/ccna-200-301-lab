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
