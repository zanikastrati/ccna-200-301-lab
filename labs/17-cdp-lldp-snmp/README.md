# Lab 17 — CDP, LLDP & SNMP (Neighbor Discovery & Monitoring)

## Problem Solved (Plain Analogy)
When verifying physical or logical links, Port-channel bundles, or device management reachability, guessing cable mappings or lacking read-only monitoring access slows down network operations. Lab 18 enables Layer 2 neighbor discovery (CDP and LLDP) and configures read-only SNMP v2c community access.

## Theory & Command Breakdown
- cdp run & sh cdp nei / sh cdp nei detail: Enables Cisco Discovery Protocol and displays neighboring devices, local/remote interfaces, platforms, and IP addresses.
- lldp run & sh lldp nei: Enables Link Layer Discovery Protocol (IEEE 802.1AB) and lists discovered neighbors.
- snmp-server community LabRO#2026 RO & sh run | inc snmp-server: Configures a read-only (RO) SNMP v2c community string for monitoring without write permissions, verified via running-config.
- no snmp-server community ... RW: Removes legacy read-write SNMP communities to reduce unauthorized configuration change risk.

## Verified Topology & Lab Credentials
- Edge-Router (10.0.0.2/30, 10.0.1.2/30, 8.8.8.1/24): enable secret = EdgeLab#2026 | username admin (priv 15) = EdgeAdmin#2026.
- Dist-Switch-1 (192.168.10.2): enable secret = Dsw1Lab#2026 | username admin (priv 15) = Dsw1Admin#2026.
- Dist-Switch-2 (192.168.10.3): enable secret = Dsw2Lab#2026 | username admin (priv 15) = Dsw2Admin#2026.
- Discovered CDP Links: Dist-Switch-1 connects to Access-Switch-1 (Gig0/2 -> Gig0/1), Edge-Router (Gig0/1 -> Gig0/0, 10.0.0.2), Access-Switch-2 (Po2 -> Fa0/21, Fa0/22, Po2), and Dist-Switch-2 (Po1 -> Fa0/1, Fa0/2, Po1, 192.168.10.3); Dist-Switch-2 connects to Edge-Router (Gig0/1 -> Gig0/1, 10.0.1.2), Access-Switch-1 (Gig0/2 -> Gig0/2), and Dist-Switch-1 (Po1 -> Fa0/1, Fa0/2, Po1, 192.168.10.2).
- Discovered LLDP Links: Dist-Switch-2 sh lldp nei shows Dist-Switch-1 over Po1 (Fa0/1, Fa0/2).

## Full CLI Configuration
### Edge-Router (enable secret: EdgeLab#2026 | admin priv 15: EdgeAdmin#2026)
```cisco
en
conf t
snmp-server community LabRO#2026 RO
exit
sh run | inc snmp-server
wr
```

### Dist-Switch-1 (enable secret: Dsw1Lab#2026 | admin priv 15: Dsw1Admin#2026)
```cisco
en
conf t
cdp run
lldp run
snmp-server community LabRO#2026 RO
exit
sh cdp nei
sh cdp nei detail
sh lldp nei
sh run | inc snmp-server
wr
```

### Dist-Switch-2 (enable secret: Dsw2Lab#2026 | admin priv 15: Dsw2Admin#2026)
```cisco
en
conf t
cdp run
lldp run
snmp-server community LabRO#2026 RO
no snmp-server community LAB-RO RW
no snmp-server community LAB-RW RW
exit
sh cdp nei
sh cdp nei detail
sh lldp nei
sh run | inc snmp-server
wr
```

## Tricks & Quick Recall
1. Use sh cdp nei detail to Confirm IPs & Port-Channels: Reveals peer IPs (10.0.0.2, 10.0.1.2, 192.168.10.2, 192.168.10.3) and Po1/Po2 member links.
2. Verify SNMP via sh run | inc snmp-server in Packet Tracer: sh snmp community and snmp-server location/contact can return % Invalid input in this image.
3. Prefer RO Over RW Communities: Read-only (RO) allows telemetry without permitting remote SNMP configuration changes.
4. Save with wr After Changes: Always write running-config to NVRAM after enabling cdp run, lldp run, and snmp-server community.
