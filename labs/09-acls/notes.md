# Lab 09 — Access Control Lists (ACLs)

## Problem Solved (Plain Analogy)
Think of a security checkpoint with ordered rules: a visitor is checked from the first rule down until a match happens, and anyone not explicitly allowed is stopped at the end. Extended ACLs let administrators filter traffic by protocol, source, destination, and port so isolated networks (such as `GUEST`) cannot reach internal subnets while still getting core services like DHCP and internet access.

## Theory
- **Standard vs Extended IP ACLs**: Standard ACLs match only on source IP address (placed closest to the destination), whereas **Extended IP ACLs** match on protocol, source address/wildcard, destination address/wildcard, and optional ports/services (such as `eq bootps` for UDP port 67).
- **Top-Down Evaluation & Implicit Deny**: IOS evaluates ACL entries sequentially from lowest to highest sequence number and stops at the first match; an implicit `deny ip any any` at the end drops all unmatched traffic.
- **Direction (`in` vs `out`)**: `in` filters packets entering the interface from the attached segment/subnet; `out` filters packets leaving the interface.

## Why We Do It This Way
- Isolating `GUEST` (`192.168.30.0/24`) from private RFC1918 ranges (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`) prevents guest traffic from reaching internal subnets while allowing DHCP (`bootps`), the default gateway (`192.168.30.1`), and remaining outbound traffic (`any`).
- Applying the ACL on the intended VLAN interface (`ip access-group GUEST_ISOLATION in`) keeps filtering targeted and verifiable.

## Topology
| ACL Name / Scope | Key Sequence Rules Observed | Intended Traffic Behavior |
| :--- | :--- | :--- |
| `GUEST_ISOLATION` (Extended) | `10 permit udp any any eq bootps` | Allows DHCP server traffic (UDP port 67) |
| `GUEST_ISOLATION` (Extended) | `20 permit ip 192.168.30.0 0.0.0.255 host 192.168.30.1` | Allows traffic to the VLAN 30 gateway (`192.168.30.1`) |
| `GUEST_ISOLATION` (Extended) | `30`, `40`, `50 deny ip 192.168.30.0 0.0.0.255 <RFC1918>` | Blocks `192.168.0.0/16`, `10.0.0.0/8`, and `172.16.0.0/12` |
| `GUEST_ISOLATION` (Extended) | `60 permit ip 192.168.30.0 0.0.0.255 any` | Permits other matching guest traffic (`implicit deny` at end) |

## Configuration
```cisco
configure terminal
ip access-list extended GUEST_ISOLATION
 permit udp any any eq bootps
 permit ip 192.168.30.0 0.0.0.255 host 192.168.30.1
 deny ip 192.168.30.0 0.0.0.255 192.168.0.0 0.0.255.255
 deny ip 192.168.30.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 192.168.30.0 0.0.0.255 172.16.0.0 0.15.255.255
 permit ip 192.168.30.0 0.0.0.255 any
exit
interface Vlan30
 ip access-group GUEST_ISOLATION in
end
```

## Verification
```cisco
show access-lists
show ip interface Vlan30
```
Expected output: `show access-lists` displays `Extended IP access list GUEST_ISOLATION` with sequence numbers `10`–`60` and hit counters (`match(es)`), and `show ip interface Vlan30` shows `GUEST_ISOLATION` applied in the inbound direction.

## Issues Encountered & Resolution
- **Misplaced ACL / HSRP Interference**: Applying `GUEST_ISOLATION` on the wrong VLAN interface (such as `Vlan10` instead of `Vlan30`) or allowing an ACL to block HSRP control traffic can disrupt gateway redundancy (`Active`/`Standby`); always verify interface assignment and `show standby brief` after applying or changing an ACL.

## Exam Key Takeaways
- Extended ACLs match on protocol, source, destination, and ports, whereas standard ACLs match only on source IP.
- Every ACL ends with an implicit `deny ip any any`, so explicit `permit` rules for required services (such as DHCP and gateway reachability) must come before broader `deny` or catch-all statements.

## Self-Check Questions
- Why is `10 permit udp any any eq bootps` placed ahead of the private-network `deny` statements in `GUEST_ISOLATION`?
- What happens if an ACL is applied to the wrong VLAN interface or blocks HSRP `Hello` packets?
- How does `show access-lists` help confirm that an ACL is actively filtering traffic?