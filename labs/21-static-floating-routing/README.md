# Lab 21 — Static Routing (IPv4 & IPv6) & Floating Static Routes

## Theory & CLI
- Default routes (0.0.0.0/0 and ::/0) match traffic when no more specific route exists.
- Specify next-hop IP (or exit-interface on point-to-point/link-local with interface) carefully to avoid unintended behavior on Ethernet.
- Floating static routes use a higher Administrative Distance (e.g., 125) than OSPF (110) so they act as automatic backup routes.

```cisco
conf t
ip route 0.0.0.0 0.0.0.0 10.0.0.1
ip route 10.65.0.0 255.255.0.0 10.65.254.2 125
ipv6 route ::/0 2001:db8:wan::1
ipv6 route 2001:db8:65::/48 GigabitEthernet0/0 fe80::2 125
do sh ip route static
do sh ipv6 route static
```
