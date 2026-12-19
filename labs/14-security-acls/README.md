# Lab 14 — Network Security Fundamentals & ACLs

## Problem Solved (Plain Analogy)
Think of a company office where visitors (`PC GUEST` on `192.168.30.2`) can get an IP via DHCP, reach their gateway (`192.168.30.1`), and access external internet (`8.8.8.8`), but cannot reach internal subnets (`192.168.10.11`, `192.168.20.52`) or `Intranet-Server` (`192.168.20.10`), while network administrators manage `Edge-Router`, `Dist-Switch-1`, and `Dist-Switch-2` over encrypted **SSH** with source-restricted **VTY** access.

## Theory
- **Top-Down & First-Match Evaluation:** IOS evaluates ACL entries sequentially from top to bottom. The first matching statement (`permit` or `deny`) takes effect immediately.
- **Implicit Deny Any:** Every ACL ends with an invisible `deny ip any any` rule. Any traffic that does not match an earlier `permit` is dropped.
- **Wildcard Mask (`0` vs `255`):** `0` means the bit must match; `255` means ignore bit (`don't care`). For a `/24` subnet (`255.255.255.0`), the wildcard mask is `0.0.0.255`.
- **Standard vs Extended ACL:**
  - **Standard ACL (`1-99`, `1300-1999`, or named):** Matches **source IP only**; place **closest to the destination** or on `line vty` (`access-class ... in`).
  - **Extended ACL (`100-199`, `2000-2699`, or named):** Matches **protocol**, **source IP/subnet**, **destination IP/subnet**, and **ports/ICMP**; place **closest to the source**.
- **Data Plane vs Management Plane:** Interface ACLs (`ip access-group`) filter forwarded traffic, whereas `line vty 0 4` with `transport input ssh`, `login local`, and `access-class ... in` protects administrative remote access.

## Verified Topology & Lab Credentials
- **Verified IP Addressing:**
  - `PC GUEST` (Guest segment): `192.168.30.2` (Gateway/VIP: `192.168.30.1`).
  - Internal host examples: `192.168.10.11`, `192.168.20.52`, and `Intranet-Server` at `192.168.20.10`.
  - `Edge-Router`: `Gi0/0` = `10.0.0.2/30`, `Gi0/1` = `10.0.1.2/30`, `Gi0/2` = `8.8.8.1/24` (external test target `8.8.8.8`).
  - `Dist-Switch-1` & `Dist-Switch-2`: `GUEST_ISOLATION` applied (`ip access-group GUEST_ISOLATION in`) allowing DHCP (`bootps`), gateway (`192.168.30.1`), and permitted traffic while blocking RFC1918 private spaces (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`).
- **Lab 15 Credentials (Lab Environment Reference):**
  - `Edge-Router`: `enable secret` = `EdgeLab#2026` | `username admin` (priv 15) = `EdgeAdmin#2026`
  - `Dist-Switch-1`: `enable secret` = `Dsw1Lab#2026` | `username admin` (priv 15) = `Dsw1Admin#2026`
  - `Dist-Switch-2`: `enable secret` = `Dsw2Lab#2026` | `username admin` (priv 15) = `Dsw2Admin#2026`

## Configuration

### 1. Device Hardening & VTY/SSH Protection (`Edge-Router`, `Dist-Switch-1`, `Dist-Switch-2`)
```cisco
en
conf t
ser pass
enable secret <DeviceSecret>
banner login ^C
AUTHORIZED ACCESS ONLY - Monitored lab device.
^C
ip domain-name lab.local
crypto key generate rsa
username admin privilege 15 secret <AdminSecret>
!
ip access-list standard VTY-MGMT-ONLY
 permit 192.168.20.0 0.0.0.255
 permit 192.168.10.0 0.0.0.255
 deny any
exit
!
line vty 0 4
 transport input ssh
 login local
 access-class VTY-MGMT-ONLY in
 exec-timeout 10 0
exit
do wr
```

### 2. Verified Guest Isolation ACL (`GUEST_ISOLATION` on `Dist-Switch-1` & `Dist-Switch-2`)
```cisco
ip access-list extended GUEST_ISOLATION
 permit udp any any eq bootps
 permit ip 192.168.30.0 0.0.0.255 host 192.168.30.1
 deny ip 192.168.30.0 0.0.0.255 192.168.0.0 0.255.255.255
 deny ip 192.168.30.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 192.168.30.0 0.0.0.255 172.16.0.0 0.15.255.255
 permit ip 192.168.30.0 0.0.0.255 any
```

## Verification
```cisco
show access-lists
show running-config | section line vty
```
From `PC GUEST` (`192.168.30.2`):
```text
ping -n 3 192.168.10.11
ping -n 3 192.168.20.52
ping -n 3 192.168.20.10
ping 8.8.8.8
```
- **Observed Result:** Pings to `192.168.10.11`, `192.168.20.52`, and `192.168.20.10` return `Destination host unreachable` (100% loss) and increment `GUEST_ISOLATION` deny counters; `ping 8.8.8.8` succeeds.

## Issues Encountered & Resolution
- **Check Existing ACLs Before Rebuilding:** `GUEST_ISOLATION` was already present and active on `Dist-Switch-1` and `Dist-Switch-2`, so we preserved it and added management hardening (`SSH` + `VTY-MGMT-ONLY`).
- **Interactive `crypto key generate rsa` & Standard ACL `deny any`:** In this IOS/Packet Tracer image, run `crypto key generate rsa` without `modulus 2048` on the same line (enter modulus when prompted), and use `deny any` (without `log`) inside `ip access-list standard`.
- **Command Context (`(config)#` vs `(config-std-nacl)#`):** ACL entries (`permit`/`deny`) must be entered inside the ACL sub-configuration prompt, not global `(config)#`.

## Exam Key Takeaways
- Standard ACLs filter **source IP only**; Extended ACLs filter **protocol, source, destination, and ports**.
- ACLs process statements **top-down** with **first match** and an **implicit deny any** at the end.
- Protecting `line vty 0 4` requires `transport input ssh`, `login local`, and a valid `access-class ... in` that permits your management subnet.

## Tricks & Quick Recall
1. **Verify Before Rebuilding:** Always inspect `show access-lists` and test from `PC GUEST` (`192.168.30.2`) first — Guest isolation may already be active from an earlier lab, preventing duplicate rules.
2. **VTY = 5 Virtual Doors from the Network:** `line vty 0 4` covers 5 concurrent remote IP sessions (`0` through `4`), whereas `console 0` is direct physical cable access.
3. **SSH vs. Telnet (`transport input ssh`):** `transport input ssh` disables cleartext `Telnet` (which exposes credentials and commands on the wire) and enforces encrypted SSH sessions.
4. **`login local` + `privilege 15`:** `login local` authenticates users against local `username` entries, while `privilege 15` grants full administrative command access.
5. **`access-class ... in` vs. `ip access-group`:** `access-class ... in` filters which source IPs can open a VTY management session to the device, whereas `ip access-group` filters transit traffic across an interface.
6. **Symmetry Across Distribution Switches (`exec-timeout 10 0` & `do wr`):** Keep identical `VTY-MGMT-ONLY` ACLs (including explicit `deny any`) on both `Dist-Switch-1` and `Dist-Switch-2`; `exec-timeout 10 0` closes idle sessions after 10 minutes, and `do wr` saves `running-config` to NVRAM without leaving configuration mode.

## Self-Check Questions
1. Why is `GUEST_ISOLATION` on `Dist-Switch-1/2` combined with `VTY-MGMT-ONLY` on `line vty 0 4` across `Edge-Router`, `Dist-Switch-1`, and `Dist-Switch-2`?
2. What happens if `deny any` is missing or if your management subnet is omitted from `VTY-MGMT-ONLY` before `access-class VTY-MGMT-ONLY in` is applied?
3. How do you verify in `show access-lists` that Guest traffic to private subnets (`192.168.0.0/16`) is being matched and blocked?
