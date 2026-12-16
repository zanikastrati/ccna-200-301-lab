# Lab 19 — GRE Tunnel, WAN/VPN Concepts & QoS Basics

## Problem Solved (Plain Analogy)
Connecting remote or logical segments over an existing IP network requires a clean logical link (GRE Tunnel), understanding when encryption/VPN (IPsec) is needed over WAN links, and prioritizing sensitive traffic (such as SSH management and real-time voice/media) when congestion occurs instead of letting bulk traffic starve critical flows.

## Theory & Command Breakdown
- GRE Tunnel (interface Tunnel0, ip address 172.16.19.1/30, tunnel source gig0/1, tunnel destination 10.0.1.1, tunnel mode gre ip): Encapsulates inner packets inside a GRE + IP header (IP protocol 47) over an existing IP underlay. GRE provides tunneling and supports multicast, but does not encrypt payload traffic on its own (unlike IPsec VPN).
- WAN & VPN Concepts: WAN connects geographically separated sites, while VPN (Virtual Private Network) establishes private or protected communication over shared/public networks. In Cisco Packet Tracer, description on Tunnel0 and global config returned % Invalid input.
- QoS (MQC: ip access-list extended, class-map, policy-map, service-policy out): Classifies traffic (CM-PRIORITY matching SSH tcp/22 and UDP 16384-32767) and applies queuing/scheduling (fair-queue on class-default) on outbound GigabitEthernet0/0 to manage latency, jitter, and packet loss. In this Packet Tracer image, set dscp ef inside policy-map returned % Invalid input and wr inside (config) required do wr.

## Verified Topology & Lab Credentials
- Edge-Router (Gig0/0: 10.0.0.2, Gig0/1: 10.0.1.2, Gig0/2: 8.8.8.1, Tunnel0: 172.16.19.1/30): enable secret = EdgeLab#2026 | username admin (priv 15) = EdgeAdmin#2026.
- Dist-Switch-1: enable secret = Dsw1Lab#2026 | username admin (priv 15) = Dsw1Admin#2026.
- Dist-Switch-2: enable secret = Dsw2Lab#2026 | username admin (priv 15) = Dsw2Admin#2026.
- Verified State: Tunnel0 is up/up (source 10.0.1.2 / Gig0/1, destination 10.0.1.1, GRE/IP); service-policy output PM-LAB-19-QOS is active on GigabitEthernet0/0 with Flow Based Fair Queueing on class-default.

## Full CLI Configuration
### Edge-Router — GRE Tunnel0 & Verification (enable secret: EdgeLab#2026 | admin priv 15: EdgeAdmin#2026)
```cisco
en
conf t
int Tunnel0
ip add 172.16.19.1 255.255.255.252
tunnel source gig0/1
tunnel destination 10.0.1.1
tunnel mode gre ip
no shut
exit
do show int Tunnel0
do show ip int brief
do wr
```

### Edge-Router — QoS Classification, Policy-Map & Verification
```cisco
en
conf t
ip access-list ext QOS-MGMT-VOICE
permit tcp any any eq 22
permit udp any any range 16384 32767
exit
class-map match-any CM-PRIORITY
match access-group name QOS-MGMT-VOICE
exit
policy-map PM-LAB-19-QOS
class CM-PRIORITY
exit
class class-default
fair-queue
exit
int gig0/0
service-policy out PM-LAB-19-QOS
exit
do sh policy-map int gig0/0
do wr
```

## Tricks & Quick Recall
1. GRE Encapsulates, IPsec Encrypts: GRE creates a tunnel over IP without encryption; pair with IPsec when confidentiality/integrity is required over untrusted WAN links.
2. Keep Underlay Reachable Outside the Tunnel: Ensure tunnel source and tunnel destination remain reachable via physical/underlay routes to avoid recursive routing loops.
3. Match Exact Policy-Map Names & Use do wr in Config Mode: Typo mismatches (such as PM-LAB19-QOS vs PM-LAB-19-QOS) fail service-policy attachment, and wr inside (config) requires do wr.
4. Check Packet Tracer CLI Limits on QoS/Description: Commands like set dscp ef or description on Tunnel0 may return % Invalid input depending on the Packet Tracer IOS image.
