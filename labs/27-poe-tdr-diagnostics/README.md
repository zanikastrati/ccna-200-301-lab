# Lab 27: PoE, TDR Cable Diagnostics and SCP Hardening (CCNA 200-301 v2.0)

Status: Verified with Packet Tracer / IOS 12.2(37)SE1 simulation limits
Section 11 Status: Open / Escalated
Credential Policy: Lab-only shortcut (no new passwords added; existing local accounts preserved)

## 1. Root Cause and Rationale
- PoE and L1/TDR constraints: BR-DSW1 exposes a 370.0W PoE budget (Fa0/1-Fa0/24 in auto/off state), while BR-ASW1 does not support show power inline in this image. Hardware TDR, per-interface error counters, and detailed STP outputs are unavailable in IOS 12.2(37)SE1 simulation, so L1/L2 health was verified via CDP, interface status, and running-config.
- Control-plane and management state: BR-DSW1 runs SSH v2.0, MGMT-VTY-ACL on VTY 0 4 and 5 15, HSRP v2 (VLAN 10 and VLAN 99 active with priority 110 and preempt), and ip scp server enable. BR-ASW1 regenerated 4096-bit RSA keys and enforces transport input ssh with login local, but still reports SSH 1.99 and lacks a verified VTY access-class.
- Residual risks: BR-DSW1 GigabitEthernet0/1 shows switchport mode access in running-config alongside CDP adjacency to BR-RTR; Section 11 remains escalated.

## 2. Affected Devices and CLI Configuration

### BR-DSW1 (10.65.10.2)
~~~cisco
en
conf t
ip scp server enable
end
wr
~~~

### BR-ASW1
~~~cisco
en
conf t
ip domain-name branch2f.local
crypto key generate rsa
line vty 0 15
transport input ssh
login local
end
wr
~~~

## 3. Verification Commands and Outputs
- BR-DSW1 sh power inline: Available 370.0W, Used 0.0W, Remaining 370.0W; wr saved.
- BR-DSW1 sh ip ssh / sh run: SSH Enabled - version 2.0, ip scp server enable, MGMT-VTY-ACL on VTY 0 4 and 5 15.
- BR-DSW1 sh ip int br (Vlan): Vlan10 (10.65.10.2), Vlan99 (10.65.99.2), Vlan254 (10.65.254.2) up/up.
- BR-DSW1 sh run (routing/scp/standby): ip routing, ip scp server enable, HSRP v2 groups 10 and 99.
- BR-ASW1 sh ip ssh: SSH Enabled - version 1.99 after 4096-bit RSA key regeneration; transport input ssh; wr saved.

## 4. CCNA Exam Takeaways and Traps
- Data plane vs control plane: up/up interfaces and active HSRP/SCP do not bypass simulator limits for TDR, STP, or SSH 1.99.
- SCP vs SFTP: IOS SCP depends on SSH and ip scp server enable; Packet Tracer lacks a full SFTP server.
- VTY hardening trap: transport input ssh and login local are incomplete without access-class and lab-only credential shortcuts must not be copied to production.
