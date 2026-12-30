# Lab 29: Control Plane vs. Data Plane, L2 Security and STP Audit (CCNA 200-301 v2.0)

## Root Cause & Rationale
- Verified BR-RTR OSPF 1 (RID 10.255.255.1) with Gi0/0/0 and Se0/1/0 saved (wr OK); BR-DSW1 runs rapid-pvst as root for VLANs 1, 10, 20, 30, 40, 50, 99, 254 (7 BLK, 33 FWD, 40 active).
- DHCP snooping is enabled on VLANs 10, 20, 30, 40, 50, 99, 254 (operational: none in simulator) with 4 bindings on BR-DSW1 (10.65.99.20, 10.65.99.23, 10.65.10.25, 10.65.10.23; lease 0).
- BR-ASW1 has portfast and bpduguard enabled in running-config, Fa0/7 notconnect on VLAN 10, and simulator CLI limits on sh errdisable recovery / sh spanning-tree root / sh spanning-tree inconsistentports.

## Affected Devices & CLI Configuration
~~~cisco
en
sh spanning-tree summary
sh ip dhcp snooping binding
sh int f0/7 status
wr
~~~

## Verification Commands & Outputs
- BR-DSW1 sh spanning-tree summary: rapid-pvst root for all 8 VLANs; wr OK.
- BR-DSW1 sh ip dhcp snooping binding: 4 entries on Fa0/3 and Fa0/5; wr OK.
- BR-DSW2 sh int status and sh ip dhcp snooping: no err-disabled; Fa0/3-5 and Gi0/2 connected trunk; wr OK.
- BR-ASW1 sh run | inc bpduguard|portfast and sh int f0/7 status: notconnect VLAN 10; wr OK.

## CCNA Exam Takeaways / Traps
- Link notconnect/down is distinct from err-disable and does not trigger BPDU guard without active BPDUs.
- Verify simulator CLI filter support before relying on pipe modifiers or advanced STP commands.
