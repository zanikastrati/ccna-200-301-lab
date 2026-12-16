# CCNA 200-301 — Exam Simulation & Common Traps

Reference material saved outside labs/ for quick exam review alongside Labs 01-21.

## 1. Exam Simulation (5/5 Verified)
- Q1 (GRE Tunnel & WAN Security): B — GRE encapsulates traffic over IP without encryption; use IPsec (such as GRE over IPsec) for confidentiality and integrity over untrusted WAN links.
- Q2 (QoS Pipeline): B — Classification and Marking (ACLs, class-maps, DSCP) identify and mark priority traffic such as VoIP before queuing, shaping, or policing.
- Q3 (802.1Q Trunking): B — Mismatched Native VLANs on a trunk trigger warnings and can misdirect untagged frames across VLANs.
- Q4 (REST APIs): C — HTTP GET retrieves data without altering state, and 200 OK indicates a successful response.
- Q5 (Cloud & AI/ML in Networking): B — AI/ML analyzes telemetry, logs, and baselines to spot anomalies and speed up troubleshooting, complementing core networking fundamentals.

## 2. High-Frequency CCNA 200-301 Traps
- STP & LACP EtherChannel: Never enable Portfast on switch-to-switch or hub links; keep speed, duplex, switchport mode, allowed VLANs, and native VLAN aligned across LACP bundle members.
- OSPF Adjacencies: Mismatched Hello/Dead timers, Area ID, subnet mask (on broadcast/point-to-point links), or authentication prevent reaching Full state.
- ACLs: Evaluated top-down with first match winning and an implicit deny all at the end; place Standard ACLs near destination and Extended ACLs near source.
- NAT/PAT & DHCP Relay: Verify inside/outside interfaces and matching ACLs for PAT; place ip helper-address on the gateway interface or SVI for cross-subnet DHCP.
- IPv6 & Wireless: IPv6 uses NDP/ICMPv6 instead of ARP and auto-generates fe80::/10 link-local addresses; 2.4 GHz has non-overlapping channels 1, 6, 11 (20 MHz) with wider range and more interference than 5 GHz.
- Automation, Cloud & AI: YAML requires spaces (no tabs); Northbound APIs connect applications/controllers while Southbound connects controllers to devices; AI/ML aids telemetry and anomaly detection without replacing core network or security design.
