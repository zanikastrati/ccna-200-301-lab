# Lab 15 — Network Security Fundamentals & ACLs

## Problem Solved (Plain Analogy)
Think of a company building where visitors (`PC GUEST`) can enter the lobby and use public internet/reception info, but cannot walk straight into server rooms or internal departments (`Intranet-Server` at `192.168.20.10`, `PC IT`, `PC STAFF`, `PC-HR`, `PC-SALES`). **Access Control Lists (ACLs)** act as security rules on routers/Layer 3 interfaces to allow intended traffic and block unauthorized paths.

## Theory
- **Top-Down & First-Match Evaluation:** IOS evaluates ACL entries sequentially from top to bottom. The first matching statement (`permit` or `deny`) takes effect immediately.
- **Implicit Deny Any:** Every ACL ends with an invisible `deny ip any any` rule. Any traffic that does not match an earlier `permit` is dropped.
- **Wildcard Mask (`0` vs `255`):** `0` means the bit must match; `255` means ignore bit (`don't care`). For a `/24` subnet (`255.255.255.0`), the wildcard mask is `0.0.0.255`.
- **Standard vs Extended ACL:**
  - **Standard ACL (`1-99`, `1300-1999`, or named):** Matches **source IP only**; place **closest to the destination**.
  - **Extended ACL (`100-199`, `2000-2699`, or named):** Matches **protocol**, **source IP/subnet**, **destination IP/subnet**, and **ports/ICMP**; place **closest to the source**.
- **Direction (`in` vs `out`):** `in` filters packets entering the interface from the attached segment; `out` filters packets exiting the interface toward the attached segment.

## Topology & Security Policy Baseline
- **Internal Server (`Intranet-Server`):** `192.168.20.10` (reachable by authorized internal segments such as IT/Staff/HR/Sales, blocked from Guest).
- **Guest Segment (`PC GUEST`):** Assumed `192.168.30.0/24` (adjust the subnet/interface to match your Packet Tracer addressing). Isolated from internal RFC1918/corporate subnets while permitting DNS (`UDP/TCP 53`) and outbound web (`TCP 80/443`) as needed.
- **Router / L3 Gateway:** Apply ACLs on the appropriate router interface or SVI facing the Guest/internal traffic path, and apply basic device hardening on IOS devices.

## Configuration

### 1. Basic Device Security Hardening (IOS)
```cisco
configure terminal
service password-encryption
enable secret StrongLabSecret123!
banner login ^C
AUTHORIZED ACCESS ONLY - Unauthorized access is monitored and logged.
^C
ip domain-name lab.local
crypto key generate rsa modulus 2048
username admin privilege 15 secret AdminSshPass123!
line vty 0 4
 transport input ssh
 login local
 exec-timeout 10 0
exit
end
```

### 2. Named Extended ACL — Isolate Guest from Internal Subnets (`GUEST-ISOLATION`)
Adjust `192.168.30.0 0.0.0.255` and internal networks (`192.168.10.0/24`, `192.168.20.0/24`) to match your exact lab IP plan:
```cisco
configure terminal
ip access-list extended GUEST-ISOLATION
 remark Block Guest from Intranet-Server and internal subnets
 deny ip 192.168.30.0 0.0.0.255 host 192.168.20.10 log
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 log
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255 log
 remark Allow Guest DNS and web traffic out to Internet/external services
 permit udp 192.168.30.0 0.0.0.255 any eq 53
 permit tcp 192.168.30.0 0.0.0.255 any eq 53
 permit tcp 192.168.30.0 0.0.0.255 any eq 80
 permit tcp 192.168.30.0 0.0.0.255 any eq 443
 permit icmp 192.168.30.0 0.0.0.255 any echo-reply
 exit
!
! Example application on the Guest-facing interface/subinterface (verify your exact interface name)
interface GigabitEthernet0/1.30
 ip access-group GUEST-ISOLATION in
exit
end
```

### 3. Named Standard ACL — Restrict VTY / Management Access (`MGMT-ACCESS`)
```cisco
configure terminal
ip access-list standard MGMT-ACCESS
 remark Allow management only from IT subnet (192.168.20.0/24)
 permit 192.168.20.0 0.0.0.255
 deny any log
exit
line vty 0 4
 access-class MGMT-ACCESS in
exit
end
```

## Verification
Run these commands in IOS and on endpoints to prove the policy works:
```cisco
show access-lists
show ip interface
show running-config | section access-list|line vty
write memory
```
On endpoints (Packet Tracer `PC-PT`):
```text
ping -n 3 192.168.20.10
```
- **Expected result from `PC GUEST` to `192.168.20.10`:** Blocked / unreachable, and match counters increment under `GUEST-ISOLATION` in `show access-lists`.
- **Expected result from authorized internal host (`PC-IT` / `PC STAFF`):** Reachable (`Reply from 192.168.20.10`).

## Issues Encountered & Resolution
- **Locking Yourself Out of VTY/Management:** Always verify your own management IP is permitted before applying `access-class ... in` on `line vty`.
- **Wrong Direction (`in` vs `out`) or Missing `permit`:** Remember the implicit `deny all` at the end of an ACL; if DNS (`port 53`) is blocked on Guest, name resolution fails even when routing exists.

## Exam Key Takeaways
- Standard ACLs filter **source IP only** (place near destination); Extended ACLs filter **protocol, source, destination, and ports** (place near source).
- ACLs process statements **top-down** with **first match** and an **implicit deny any** at the end.
- Editing a numbered ACL in place can be tricky; **named ACLs** allow sequence numbers (`10`, `20`, ...) for clean insertion or removal.

## Tricks & Quick Recall
- **Top-Down + Implicit Deny**: ACLs are read **line by line from top to bottom** — first match wins, and there is always an invisible `deny ip any any` at the very end.
- **Placement Rule**: Put **Standard ACLs** close to the *destination* (they only check source IP) and **Extended ACLs** close to the *source* (they filter source, destination, protocol, and port).
- **Wildcard Trick**: `0` = *must match*, `255` = *don't care* (`0.0.0.255` matches the last octet freely for a `/24`).
- **Verify**: `show access-lists`, `show ip interface <if>`.

## Self-Check Questions
1. Why should an Extended ACL generally be placed closer to the source while a Standard ACL is placed closer to the destination?
2. What happens to traffic that does not match any `permit` or `deny` line in an ACL?
3. How do you confirm via IOS CLI that a `deny` rule in `GUEST-ISOLATION` is actively dropping traffic?