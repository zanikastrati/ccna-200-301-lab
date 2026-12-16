# Lab 10 — NAT (PAT) & DHCP

## Problem Solved (Plain Analogy)
Think of a company reception desk where internal extensions share a single outgoing path while hosts obtain network settings automatically instead of manual entry. NAT overload (PAT) maps internal IPv4 addresses to an outgoing interface address, while DHCP automates IP configuration (with relay/helper forwarding across subnets when needed).

## Theory
- **NAT Overload (PAT)**: Maps multiple internal `inside` IPv4 addresses onto an `outside` interface IP using transport port translation so return traffic is tracked back to the originating host.
- **NAT Interface Roles (`inside` / `outside`)**: Defines internal vs external boundaries on the router (`ip nat inside` and `ip nat outside`).
- **DHCP & Relay (`ip helper-address` / `service dhcp`)**: DHCP provides IP addressing dynamically; `ip helper-address` relays client DHCP broadcasts across Layer 3 boundaries to a DHCP server, while `no service dhcp` disables local IOS DHCP server service on a device.

## Why We Do It This Way
- Configuring `ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload` on `Edge-Router` allows traffic matching `NAT_TRAFFIC` to exit through `GigabitEthernet0/1` using PAT.
- Keeping `no service dhcp` on `Dist-Switch-2` reflects local DHCP service disabled on that switch while `permit udp any any eq bootps` in `GUEST_ISOLATION` allows DHCP server port 67 traffic.

## Topology
| Device | Observed NAT / DHCP Configuration | Purpose |
| :--- | :--- | :--- |
| `Edge-Router` | `ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload` | NAT overload (PAT) using ACL `NAT_TRAFFIC` out `GigabitEthernet0/1` |
| `Dist-Switch-2` | `no service dhcp`; `permit udp any any eq bootps` in `GUEST_ISOLATION` | Local DHCP service off on switch; UDP/67 permitted in guest ACL |

## Configuration
```cisco
configure terminal
ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload
interface GigabitEthernet0/1
 ip nat outside
exit
interface Vlan10
 ip helper-address <DHCP-Server-IP>
end
```

## Verification
```cisco
show ip nat translations
show ip nat statistics
show ip dhcp binding
```
Expected output: `show ip nat translations` displays active inside/outside translations when traffic matches `NAT_TRAFFIC`, and `show ip nat statistics` shows translation counters.

## Issues Encountered & Resolution
- **Guest VLAN & DHCP**: Keep `permit udp any any eq bootps` ahead of private-network `deny` statements in `GUEST_ISOLATION` so DHCP exchanges are not blocked when guest isolation is active.

## Exam Key Takeaways
- PAT uses port numbers alongside IP translation to support multiple inside hosts over one outside IP.
- DHCP broadcasts do not cross routers by default unless forwarded by a relay agent (`ip helper-address`).

## Self-Check Questions
- What role does `overload` play in `ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload`?
- Why is `ip helper-address` needed when a DHCP client and DHCP server are in separate VLANs/subnets?
- How do `show ip nat translations` and `show ip nat statistics` verify NAT operation?

## Tricks & Quick Recall
- **NAT / PAT (overload) Trick**: PAT is like a *company switchboard* — many internal private IPs share one outside IP by tracking unique **source ports**.
- **Inside vs. Outside Direction**: ip nat inside faces the LAN, ip nat outside faces the WAN/ISP — mixing these up is the #1 NAT mistake.
- **DHCP Relay (ip helper-address)**: Because DHCP discovery uses broadcasts, when the DHCP server is in another subnet/VLAN, configure ip helper-address <dhcp-server-ip> on the router/SVI gateway.
- **Verify**: show ip nat translations, show ip nat statistics, show ip dhcp binding, show ip dhcp pool.
