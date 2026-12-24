# Lab 25 - VRRP and FHRP Hardening

## Lab 25 - VRRP vs. HSRP & FHRP Hardening (CCNA v2.0)

### Root Cause & Rationale
In `designs/branch-office-2f-65users` (Section 11 remains Open / Escalated; `10.65.50.10`, `SW-ROGUE Fa0/1` disconnected, `NAT_TRAFFICE`, `Vlan40`, `VTY-MGMT-ONLY` ordering, and `enable secret` restore remain UNVERIFIED), `BR-DSW1` and `BR-DSW2` run HSRPv2 on `Vlan10` and `Vlan99`. Testing VRRP and HSRP `preempt delay` in the lab image confirmed both are unsupported on this platform, so `Vlan40` was shut down, `Vlan10` HSRP timers were aligned to `1s/3s`, and failover/preemption was verified.

### Affected Devices & CLI Configuration
~~~cisco
BR-DSW1#conf t
int vlan 40
 shut
exit
int vlan 10
 standby 10 timers 1 3
end
wr

BR-DSW2#conf t
int vlan 40
 shut
exit
int vlan 10
 standby 10 timers 1 3
end
wr
~~~

### Verification Commands & Outputs
~~~cisco
BR-DSW1#sh standby br
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   110 P Active   local           10.65.10.3      10.65.10.1
Vl99        99   110 P Active   local           10.65.99.3      10.65.99.1

BR-DSW2#sh standby
Vlan10 - Group 10 (version 2)
  State is Standby
    8 state changes, last state change 00:00:28
  Hello time 1 sec, hold time 3 sec
  Priority 100 (default 100)
Vlan99 - Group 99 (version 2)
  State is Standby
    10 state changes, last state change 00:00:46
  Hello time 3 sec, hold time 10 sec
  Priority 100 (default 100)

BR-DSW1#
%HSRP-6-STATECHANGE: Vlan10 Grp 10 state Standby -> Active
~~~

### CCNA Exam Takeaways / Traps
- VRRP is an open standard (preemption enabled by default, 1s advertisements); HSRP is Cisco proprietary (preemption disabled by default, 3s/10s defaults), and lab images may reject `vrrp` or `standby preempt delay`.
- Keep SVI timers symmetric across peers (`Vlan10` at `1s/3s`), verify state transitions with `sh standby br`, and leave unverified design items (`Vlan40`) isolated until audited.
