# Lab 13 — Network Management (DNS, NTP, Syslog & SNMP)

## Problem Solved (Plain Analogy)
Think of a network operation where clocks drift out of sync, logs stay trapped on individual devices, and engineers type raw IP addresses instead of names. Network management protocols keep device timestamps aligned (`NTP`), centralize event logs (`Syslog`), resolve hostnames (`DNS`), and expose device telemetry (`SNMP`).

## Theory
- **DNS (Domain Name System)**: Resolves domain and host names to IP addresses (`ip domain-lookup`, `ip name-server <ip>`) so devices and administrators can reach targets by name.
- **NTP (Network Time Protocol)**: Synchronizes clocks across routers, switches, and servers so log timestamps and troubleshooting timelines match (`ntp server <ip>`).
- **Syslog**: Sends system event and error messages from network devices to a centralized logging server (`logging host <ip>`, `logging trap <level>`, and `service timestamps log datetime msec` for accurate timestamps).
- **SNMP (Simple Network Management Protocol)**: Allows monitoring/management access to network devices (`snmp-server community <string>`).

## Why We Do It This Way
- Configuring `ip domain-lookup`, `ip name-server 8.8.8.8`, `ntp server 8.8.8.8`, `service timestamps log datetime msec`, `logging host 8.8.8.8`, and SNMP community strings across `Edge-Router`, `Dist-Switch-1`, and `Dist-Switch-2` with `Internet-DNS` (`8.8.8.8`) keeps name resolution, timestamps, event logging, and monitoring consistent and persisted with `write memory`.

## Topology
| Device / Node | Observed Lab Configuration | Purpose |
| :--- | :--- | :--- |
| `Edge-Router` | `ip domain-lookup`, `ip name-server 8.8.8.8`, `ntp server 8.8.8.8`, `service timestamps log datetime msec`, `logging host 8.8.8.8`, `snmp-server community LAB-RO ro`, `snmp-server community LAB-RW rw`, `write memory` | Router DNS, NTP, Syslog, and SNMP configuration |
| `Dist-Switch-1` | `ip domain-lookup`, `ip name-server 8.8.8.8`, `ntp server 8.8.8.8`, `service timestamps log datetime msec`, `logging host 8.8.8.8`, `snmp-server community LAB-RO ro`, `snmp-server community LAB-RW rw`, `write memory` | Distribution switch DNS, NTP, Syslog, and SNMP configuration |
| `Dist-Switch-2` | `ip domain-lookup`, `ip name-server 8.8.8.8`, `ntp server 8.8.8.8`, `service timestamps log datetime msec`, `logging host 8.8.8.8`, `snmp-server community LAB-RO`, `snmp-server community LAB-RW`, `write memory` | Distribution switch DNS, NTP (`8.8.8.8` association), Syslog, and SNMP configuration |

## Configuration
```cisco
configure terminal
ip domain-lookup
ip name-server 8.8.8.8
ntp server 8.8.8.8
service timestamps log datetime msec
logging host 8.8.8.8
! Edge-Router & Dist-Switch-1:
snmp-server community LAB-RO ro
snmp-server community LAB-RW rw
! Dist-Switch-2:
snmp-server community LAB-RO
snmp-server community LAB-RW
end
write memory
```

## Verification
```cisco
show clock
show ntp status
show ntp associations
show logging
show hosts
show snmp community
```
Expected output: `show ntp associations` shows `8.8.8.8` on `Dist-Switch-2` while `show clock` and `show ntp status` remain unsynchronized (`stratum 16`) in Packet Tracer; `show logging` displays `service timestamps log datetime msec` and `8.8.8.8` (`udp port 514`); `show snmp community` confirms `LAB-RO` and `LAB-RW`.

## Issues Encountered & Resolution
- **Packet Tracer IOS Command Differences**: `logging trap informational` and `logging trap 6` returned `% Invalid input` (`logging trap ?` only supported `debugging` or `<cr>`); `snmp-server contact`, `location`, `enable traps`, and `host` were unsupported on these images, and `Dist-Switch-2` accepted `snmp-server community <WORD>` without `ro`/`rw`.

## Exam Key Takeaways
- **DNS** (UDP/TCP 53), **NTP** (UDP 123), **Syslog** (UDP 514), and **SNMP** (UDP 161/162) cover name resolution, time sync, event logging, and device monitoring.
- Always save running changes with `write memory`.

## Self-Check Questions
- Why is NTP time sync important when reviewing Syslog events across multiple devices?
- How do `ip domain-lookup` and `ip name-server 8.8.8.8` work together on a Cisco device?
- Why did `Dist-Switch-2` accept `snmp-server community LAB-RO` without `ro`/`rw`?

## Tricks & Quick Recall
- **4 Management Pillars**: **DNS (UDP/TCP 53)** = *name-to-IP lookup*, **NTP (UDP 123)** = *synced clocks* so logs tell the true timeline, **Syslog (UDP 514)** = *central log collector*, **SNMP (UDP 161/162)** = *device monitoring/traps*.
- **Why NTP Matters for Security/Logs**: Without synced time across routers/switches, correlating Syslog events during an incident becomes guesswork.
- **Verify**: show ntp status, show logging, show snmp.
