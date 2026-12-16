# Lab 23 — IPv6 Routing & Services (OSPFv3, SLAAC/DHCPv6, IPv6 ACLs)

## Theory & CLI
- Enable ipv6 unicast-routing globally on routers to forward IPv6 packets across interfaces.
- SLAAC uses Router Advertisements (ICMPv6 RA) for prefix/gateway discovery; DHCPv6 provides stateful addresses or stateless options.
- IPv6 ACLs use ipv6 access-list and ipv6 traffic-filter with an implicit deny ipv6 any any at the end.

```cisco
conf t
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 19.19.19.19
 exit
int gig0/1
 ipv6 add 2001:db8:19::1/64
 ipv6 ospf 1 area 0
 no shut
exit
ipv6 access-list V6-MGMT-FILTER
 permit tcp any any eq 22
 permit icmp any any
 exit
int gig0/0
 ipv6 traffic-filter V6-MGMT-FILTER in
 exit
do sh ipv6 protocols
do sh ipv6 interface brief
```
