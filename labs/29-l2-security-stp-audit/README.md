# Lab 29 - L2 Security & STP Audit (CCNA v2.0)
- BR-RTR OSPF 1 saved; BR-DSW1 rapid-pvst root for VLANs 1,10,20,30,40,50,99,254.
- DHCP snooping enabled (4 bindings on BR-DSW1); BR-ASW1 portfast + bpduguard, Fa0/7 notconnect.
~~~cisco
en
sh spanning-tree summary
sh ip dhcp snooping binding
sh int f0/7 status
wr
~~~
