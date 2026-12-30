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

## Verification Commands & Outputs

- inventory.ini (SHA256: EC6D06ADBEF490ECA373CF57C74D125790D945B4A901EDB618794299B78E1542, 0 tabs): defines [switches_core] with BR-DSW1 (ansible_network_os=ios, ansible_connection=network_cli, ansible_user=netadmin).
- audit.yml (SHA256: F711205FDB782D072561C5A668F5BC244C71D895AE3BE05A8B709BA69AD41528, 0 tabs): read-only cisco.ios.ios_command playbook verified with MGMT-VTY-ACL and VS Code YAML with Script.
- Packet Tracer CLI limitation: sh ip ospf int Vl254 returned Invalid input; sh ip route ospf returned empty output in that capture.

## CCNA Exam Takeaways / Traps

- OSPF FULL adjacency (Control Plane) does not guarantee RIB route installation or Data Plane reachability.
- Standard VTY ACLs filter source IPv4 only and must be paired with SSH transport, AAA, and saved config (wr).
- Always verify zero tabs, exact ACL naming, and SHA256 hashes before syncing IaC artifacts to Git.

