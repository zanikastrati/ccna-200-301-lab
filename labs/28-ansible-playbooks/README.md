# Lab 28 - Ansible Playbooks & Control Plane Audit Artifacts

## Root Cause & Rationale

Cisco Packet Tracer is an isolated simulation environment and does not expose a network_cli or SSH bridge from the Windows host to BR-DSW1 (10.65.99.2), and no local ansible-playbook or Python PyYAML parser is installed on this Windows workstation. Local authoring, Base64 byte verification (zero tabs), SHA256 integrity checks, and ACL name parity (MGMT-VTY-ACL) were required before committing artifacts to origin/main.

## Affected Devices & CLI Configuration

- BR-DSW1 (10.65.99.2): SVIs Vlan10 (10.65.10.2), Vlan99 (10.65.99.2), and Vlan254 (10.65.254.2) up/up; Vlan1 and Vlan40 administratively down; OSPF adjacencies FULL/DR (10.255.255.1, 10.65.254.1) and FULL/BDR (3.3.3.3, 10.65.254.3) on Vlan254; MGMT-VTY-ACL permitting 10.65.99.0/24.

~~~cisco
en
sh ip int br
sh ip ospf nei
sh access-lists MGMT-VTY-ACL
sh standby br
wr
~~~

