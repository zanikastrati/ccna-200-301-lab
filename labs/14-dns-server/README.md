# Lab 14 — DNS Server (Internal vs. External Resolution & DHCP Alignment)

## Problem Solved (Plain Analogy)
Think of a company with **two contact books**:
- **`Intranet-Server` (`192.168.20.10`)** is the **internal office directory** (`intranet.kompania.local`), while **`Internet-DNS` (`8.8.8.8`)** is the **external public directory** (`cisco.com`).
- DNS only translates **names to IP addresses**; actually reaching the destination still depends on the **Default Gateway**, **routing/NAT**, and **which DNS server the client actually queries**.

## Theory
- **DNS (`UDP/TCP 53`)**: Maps domain/host names to IP addresses (`A Record`), so clients do not need to memorize raw IPs.
- **Exact Name Matching**: DNS resolves exact strings (`cisco.com` vs. `www.cisco.com`); an unregistered name returns `Non-existent domain`.
- **Client DNS Source**: A client (`PC-IT`, `PC-GUEST`) queries whichever **DNS Server** IP is configured statically or delivered via **DHCP**.

## Topology & Observed Configuration
| Node / Host | IP / Role | Observed Configuration & Behavior |
| :--- | :--- | :--- |
| `Intranet-Server` | `192.168.20.10` (GW `192.168.20.1`, DNS `192.168.20.10`) | **DNS Service `On`**: `cisco.com` (`A Record` -> `8.8.8.8`) and `intranet.kompania.local` (`A Record` -> `192.168.20.10`). **DHCP Service `On`**: `serverPool` (`192.168.20.1`, DNS `192.168.20.10`, start `192.168.20.50`), `Pool 1 (VLAN10_STAFF)` (`192.168.10.1`, DNS `192.168.20.10`, start `192.168.10.50`), `Pool 3 ...` (`192.168.30.1`, DNS `8.8.8.8`, start `192.168.30.50`). |
| `Internet-DNS` | `8.8.8.8` (External DNS) | **DNS Service `On`**: resolves `cisco.com` -> `8.8.8.8` (default Packet Tracer `serverpool` has start IP `8.8.8.0`). |
| `PC-IT` | `192.168.20.16/24` (GW `192.168.20.1`) | `ipconfig /all` showed `DHCP Servers: 192.168.20.2` and `DNS Servers: 8.8.8.8`. `nslookup cisco.com` and `ping cisco.com` succeeded via `8.8.8.8`; `nslookup intranet.kompania.local` returned `Non-existent domain` while querying `8.8.8.8`. |
| `PC-GUEST` | External DNS (`8.8.8.8`) | `nslookup intranet.kompania.local` against `8.8.8.8` timed out / returned `Non-existent domain` (internal name isolated from external DNS). |

## Verification Commands & Notes
```text
ipconfig /all
nslookup cisco.com
ping cisco.com
nslookup intranet.kompania.local
```
- **Windows vs. Linux `ping` flag**: Packet Tracer `PC-PT` uses Windows syntax (`ping -n 3 <host>`), whereas `ping -c 3` returns `Invalid Command`.

## Exam Key Takeaways
- Verify **which DNS server** a client is actually querying (`ipconfig /all`) before troubleshooting DNS records.
- DNS resolution (`UDP/TCP 53`) works together with **Layer 3 routing / NAT** to reach external targets.
- Keep internal domain records (`*.kompania.local`) separate from external/guest DNS flows.

## Self-Check Questions
1. Why did `nslookup intranet.kompania.local` fail on `PC-IT` even after adding the `A Record` on `Intranet-Server` (`192.168.20.10`)?
2. Why did `ping -c 3 www.cisco.com` fail on `PC-IT`?
3. Why does DNS resolution succeeding not guarantee HTTP/ICMP reachability on its own?

## Tricks & Quick Recall
- **Check Which DNS the Client Actually Uses**: Always run ipconfig /all first — a client can fail internal name resolution simply because it received or has an external DNS (8.8.8.8) instead of Intranet-Server (192.168.20.10).
- **Name Resolution != Reachability**: Getting an IP from 
slookup only proves DNS worked; ping / HTTP still depends on routing, gateways, NAT, and ACLs.
- **Windows vs. Linux ping in PT**: Packet Tracer PC-PT uses ping -n <count> (not -c).
- **Verify**: ipconfig /all, 
slookup <name>, ping -n 3 <target>.
