# Lab 20 — Cloud Networking, AI/ML in Networking & CCNA 200-301 Readiness

## Problem Solved (Plain Analogy)
As enterprise networks connect to Cloud environments and generate continuous telemetry across routers, switches, wireless, and WAN links, engineers need clear mental models for Virtual Private Clouds (VPCs), hybrid connectivity (VPN vs. dedicated links), and how AI/ML assists with anomaly detection and troubleshooting alongside core CCNA 200-301 fundamentals.

## Theory & Command Breakdown
- Cloud Service & Deployment Models (IaaS, PaaS, SaaS; Public, Private, Hybrid): IaaS provides virtualized compute, storage, and network resources (VPC/subnets); PaaS provides managed application/runtime platforms; SaaS delivers ready-to-use applications. Hybrid architectures connect on-premises networks to Cloud resources over VPN or dedicated links.
- Cloud Network Segmentation & Connectivity: VPCs divide address space into subnets (such as public and private subnets) and apply security controls/routing to isolate workloads and connect safely to on-premises sites.
- AI & Machine Learning in Networking: Uses telemetry, logs, and historical baselines to detect anomalies, correlate faults across devices, and speed up troubleshooting while keeping human engineering verification in place.
- CCNA 200-301 Readiness Check: Core IPv4/IPv6 addressing, VLAN/Trunk/STP/LACP switching, HSRP/OSPF routing, ACL/NAT/DHCP/Layer 2 security, NTP/Syslog/CDP/LLDP/SNMP, GRE/WAN/QoS, and JSON/YAML/REST APIs/Automation are all covered across Labs 01-21.

## Verified Lab Baseline & Credentials
- Edge-Router (Gig0/0: 10.0.0.2, Gig0/1: 10.0.1.2, Gig0/2: 8.8.8.1, Tunnel0: 172.16.19.1/30, PM-LAB-19-QOS active): enable secret = EdgeLab#2026 | username admin (priv 15) = EdgeAdmin#2026.
- Dist-Switch-1: enable secret = Dsw1Lab#2026 | username admin (priv 15) = Dsw1Admin#2026.
- Dist-Switch-2: enable secret = Dsw2Lab#2026 | username admin (priv 15) = Dsw2Admin#2026.

## Quick Verification Commands (Edge-Router)
```cisco
en
do show ip int brief
do show policy-map int gig0/0
```

## Tricks & Quick Recall
1. IaaS vs. PaaS vs. SaaS: Infrastructure (VM/VPC/storage) vs. Platform (runtime/DB) vs. Software (finished app).
2. Hybrid Links Balance Cost and Predictability: VPN over WAN/Internet is flexible and cost-effective; dedicated private links provide more consistent latency and isolation.
3. AI/ML Augments Network Engineering: Great for spotting anomalies and correlating alerts from telemetry, but always validate root cause and changes in the network.
4. Exam Strategy for CCNA 200-301: Combine hands-on CLI/topology reasoning with careful reading of questions on IPv6, Wireless, Security, Automation, and Cloud/AI.
