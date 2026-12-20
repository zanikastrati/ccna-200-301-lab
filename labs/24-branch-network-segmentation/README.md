# Lab 24 — Branch Network Segmentation (NAT, DHCP, Guest ACL)

## 1. Problem Solved
Segmenting a multi-site network with centralized DHCP, routing between sites, strict isolation for VLAN 40 (Guest) and NAT access to the internet (8.8.8.8).

## 2. Main Changes
- Added static routes on Edge-Router for 192.168.20.0/24 and 192.168.30.0/24 (next hop 10.0.1.1).
- Added ACL-GUEST-ISOLATION to block 10.65.0.0/16, 172.16.0.0/12 and 192.168.0.0/16 from 10.65.40.0/24.
- Included 10.65.40.0/24 in NAT_TRAFFIC and moved the NAT overload to GigabitEthernet0/2.
- Removed the wrong NAT overload statement on GigabitEthernet0/1. The Vlan40 SVI on Edge-Router was flagged for shutdown (not verified).

## 3. Ping Results
- PC-F2-MGMT -> 192.168.10.11: 0% loss
- PC-F2-MGMT -> 192.168.20.11: 25% loss (probably the first ping lost during ARP, not verified)
- PC-F2-MGMT -> 192.168.20.12: 25% loss (probably the first ping lost during ARP, not verified)
- PC-F2-MGMT -> 192.168.30.11: 100% loss (open issue)
- PC-GUEST -> 8.8.8.8: 0% loss
- PC-GUEST -> 192.168.10.11: Blocked
- PC-GUEST -> 10.65.99.1: Blocked

## 4. Configuration (Edge-Router)
~~~cisco
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.1.1
ip route 192.168.30.0 255.255.255.0 10.0.1.1
ip access-list standard NAT_TRAFFIC
 permit 10.65.40.0 0.0.0.255
exit
no ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload
ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/2 overload
ip access-list extended ACL-GUEST-ISOLATION
 deny ip 10.65.40.0 0.0.0.255 10.65.0.0 0.0.255.255
 deny ip 10.65.40.0 0.0.0.255 172.16.0.0 0.0.15.255
 deny ip 10.65.40.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip 10.65.40.0 0.0.0.255 any
exit
end
write memory
~~~

## 5. Verification
~~~cisco
show ip route
show ip nat translations
show ip nat statistics
show access-lists ACL-GUEST-ISOLATION
~~~

## 6. Open Items
- 192.168.30.11 does not answer (100% loss). Check the host, its gateway and the VLAN 30 configuration.
- The interface and direction where ACL-GUEST-ISOLATION is applied are not recorded. Dist-Switch-1 also defines an ACL with this name, but it is not applied to any interface there.
- The unused SVI Vlan40 and the misspelled ACL NAT_TRAFFICE (typo) still need to be verified and cleaned up.
