# Lab 14 — Layer 2 Security (Port Security, DHCP Snooping & Dynamic ARP Inspection)

## Problem Solved (Plain Analogy)
Think of an office building where ACLs at the doors (`Lab 14`) control who can move between departments (`Layer 3/4`), while `Lab 15` locks down the internal hallways and wiring closets (`Layer 2`) so an unauthorized host cannot flood the switch MAC table, hand out fake IP/gateway leases (Rogue DHCP), or forge ARP replies (ARP Spoofing/MITM) to impersonate `192.168.30.1` or `Intranet-Server` (`192.168.20.10`).

## Theory & Command Breakdown
- **Port Security (`sw mode access`, `sw port-security`, `sw port-security maximum 2`, `sw port-security mac-address sticky`, `sw port-security violation restrict`):**
  - Applied on `access` ports facing end hosts (`f0/3 - 10` on access switches), never on `trunk` or uplink ports.
  - `sw mode access` locks the port into static access mode so port security is permitted.
  - `sw port-security` enables MAC address control on the interface.
  - `sw port-security maximum 2` caps allowed MAC addresses per port.
  - `sw port-security mac-address sticky` records dynamically learned MAC addresses in the running configuration so they persist after `wr`.
  - `sw port-security violation restrict` drops offending packets, increments violation counters, and logs alerts without shutting down the port (`err-disable`).
- **DHCP Snooping (`ip dhcp snooping`, `ip dhcp snooping vlan 10,20,30`, `no ip dhcp snooping information option`, `ip dhcp snooping trust`):**
  - `ip dhcp snooping` enables DHCP inspection globally to block rogue DHCP servers on untrusted host ports and build the DHCP snooping binding table (`MAC + IP + VLAN + Interface`).
  - `ip dhcp snooping vlan 10,20,30` restricts snooping to target user/guest VLANs (`10, 20, 30`).
  - `no ip dhcp snooping information option` disables DHCP Option 82 insertion where not needed by the lab topology/DHCP server.
  - `ip dhcp snooping trust` marks uplink/trunk interfaces (`FastEthernet0/1`, `FastEthernet0/2`, and `GigabitEthernet0/2` on distribution switches) as trusted for legitimate DHCP responses.
- **Dynamic ARP Inspection / DAI (`ip arp inspection vlan 10,20,30`, `ip arp inspection trust`):**
  - `ip arp inspection vlan 10,20,30` validates ARP packets on VLANs `10, 20, 30` to prevent ARP spoofing/poisoning.
  - `ip arp inspection trust` marks infrastructure uplink/trunk ports (`FastEthernet0/1`, `FastEthernet0/2`, `GigabitEthernet0/2`) as trusted so legitimate infrastructure ARP traffic is not dropped.

## Verified Topology & Lab Credentials
- **Verified IP Addressing Context:**
  - `PC GUEST` (Guest segment): `192.168.30.2` (Gateway/VIP: `192.168.30.1`, HSRP virtual MAC `0000.0c07.ac1e`).
  - Internal reference hosts: `192.168.10.11`, `192.168.20.52`, and `Intranet-Server` at `192.168.20.10`.
  - `Edge-Router`: `Gi0/0` = `10.0.0.2/30`, `Gi0/1` = `10.0.1.2/30`, `Gi0/2` = `8.8.8.1/24`.
  - `Dist-Switch-1` & `Dist-Switch-2`: DHCP Snooping and DAI configured on VLANs `10,20,30` with `FastEthernet0/1`, `FastEthernet0/2`, and `GigabitEthernet0/2` trusted and saved via `do wr`.
- **Lab Credentials Reference:**
  - `Edge-Router`: `enable secret` = `EdgeLab#2026` | `username admin` (priv 15) = `EdgeAdmin#2026`
  - `Dist-Switch-1`: `enable secret` = `Dsw1Lab#2026` | `username admin` (priv 15) = `Dsw1Admin#2026`
  - `Dist-Switch-2`: `enable secret` = `Dsw2Lab#2026` | `username admin` (priv 15) = `Dsw2Admin#2026`

## Configuration

### 1. Distribution Layer — DHCP Snooping & DAI (`Dist-Switch-1` & `Dist-Switch-2`)
```cisco
en
conf t
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
no ip dhcp snooping information option
ip arp inspection vlan 10,20,30
int range f0/1 - 2
 ip dhcp snooping trust
 ip arp inspection trust
exit
int g0/2
 ip dhcp snooping trust
 ip arp inspection trust
exit
do wr
```

### 2. Access Layer — Port Security on Host Ports (`Access-Switch-1` / `Access-Switch-2`)
```cisco
en
conf t
int range f0/3 - 10
 sw mode access
 sw port-security
 sw port-security maximum 2
 sw port-security mac-address sticky
 sw port-security violation restrict
exit
do wr
```

## Verification & Test Results
```text
C:\>ping -n 3 192.168.30.1
Packets: Sent = 3, Received = 3, Lost = 0 (0% loss)

C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.30.1          0000.0c07.ac1e        dynamic
```
```cisco
sh ip arp inspection statistics
sh mac address-table
sh ip dhcp snooping
sh ip arp inspection vlan 30
wr
```
- **Observed Result:** `ping -n 3 192.168.30.1` from `PC GUEST` (`192.168.30.2`) succeeds with `0% loss` (`<1ms`), resolving gateway `192.168.30.1` to HSRP virtual MAC `0000.0c07.ac1e` (`dynamic`). `sh mac address-table` confirms dynamic MAC learning across `Gig0/2` (VLANs `1, 10, 20, 30` on `Dist-Switch-2`; VLAN `20` and `Po1`/`Po2`/`Fa0/1`/`Fa0/2`/`Fa0/21` on `Dist-Switch-1`), while `sh ip arp inspection statistics` reads `0` across counters in Packet Tracer.

## Issues Encountered & Resolution
- **Combined `int range` with Mixed Interface Types & `Port-channel` Trust:** Mixing `FastEthernet` and `Port-channel` in one `int range` or applying `ip dhcp snooping trust` directly on `Port-channel1` triggered `% Invalid input`; applying `trust` on physical uplink/trunk interfaces (`FastEthernet0/1`, `FastEthernet0/2`, `GigabitEthernet0/2`) worked cleanly and was saved via `do wr`.
- **`do` Prefix Outside Configuration Mode:** `do` is only valid inside `(config)`/sub-config modes; at `#`, run `sh ...` or `wr` directly.
- **`sh mac address-table` Syntax:** Use `sh mac address-table` (with a space between `mac` and `address-table`, without a hyphen or trailing `vlan 30` filter in this image).

## Exam Key Takeaways
- Port security applies to `access` ports; uplink/trunk ports must be `trusted` for DHCP snooping and DAI.
- DHCP snooping builds the IP-to-MAC binding table that DAI relies on to validate ARP traffic.
- `restrict` drops unauthorized frames and increments counters without putting the interface into `err-disable`.

## Tricks & Quick Recall
1. **Recognize HSRP Virtual MAC (`0000.0c07.ac1e`):** The `0000.0c07.ac` prefix identifies HSRP, and `0x1e` equals `30` (VLAN/group 30).
2. **Verify Trunk/Uplink Ports with `sh mac address-table`:** When an interface (`Gig0/2`) carries multiple VLANs (`10, 20, 30`), mark it `trusted` for both DHCP Snooping and DAI.
3. **Access Only for Port Security, Trust on Uplinks:** Apply port security on host `access` ports and `trust` (`ip dhcp snooping trust` / `ip arp inspection trust`) on infrastructure uplinks/trunks (`FastEthernet0/1`, `FastEthernet0/2`, `GigabitEthernet0/2`).
4. **Sticky Saves MACs to Config:** `sw port-security mac-address sticky` records learned MACs in the running config so `wr` preserves them across reboots.
5. **CLI Mode & `do` Discipline:** Use `do` only inside `(config)` modes (omit `do` at `#`), and save immediately with `do wr` once verified.

## Self-Check Questions
1. Why must trunk/uplink ports such as `Gig0/2` (carrying VLANs `10`, `20`, and `30`) be marked `trusted` for both DHCP Snooping and DAI?
2. How does `sw port-security violation restrict` differ from `shutdown` during a MAC violation?
3. What does MAC address `0000.0c07.ac1e` in `arp -a` for `192.168.30.1` indicate about the gateway redundancy mechanism?
