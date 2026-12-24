# Lab 26 - L2 Hardening

## Lab 26 - L2 Hardening (Storm Control & Port Security)

### Root Cause & Rationale
- Verified Layer 2 Data Plane and Control Plane hardening on `BR-DSW1` (IOS `12.2(37)SE1`) for access ports `Fa0/1` and `Fa0/6-8` (`Vlan40` remains `administratively down`, and Section 11 / `192.168.30.11` remains `Open / Escalated` outside this switch).
- Platform capability checks showed `12.2(37)SE1` supports `storm-control broadcast level <0.0-100.0>` with a single rising threshold (`5%`), while `multicast` storm control, `action trap`, dual rising/falling thresholds, and IPv6 RA Guard are unsupported on this image.
- `logging synchronous` was enabled on `line con 0` and persisted to NVRAM (`4694 bytes`).

### Affected Devices & CLI Configuration
- Device: `BR-DSW1` (Cisco IOS `12.2(37)SE1`)

~~~cisco
conf t
line con 0
logging synchronous
exit
interface range fa0/1 , fa0/6 - 8
switchport mode access
switchport port-security
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security violation restrict
storm-control broadcast level 5
end
wr
~~~

### Verification Commands & Outputs
- `show storm-control broadcast`: `Fa0/1`, `Fa0/6`, `Fa0/7`, `Fa0/8` all show `Link Down`, `5.00%` upper/lower, `0.00%` current.
- `show port-security`: `Fa0/1`, `Fa0/6`, `Fa0/7`, `Fa0/8` show `MaxSecureAddr = 2`, `CurrentAddr = 0`, `SecurityViolation = 0`, `Restrict`.
- `show interfaces trunk`: `Fa0/2`, `Fa0/3`, `Fa0/5`, `Gig0/2` active `802.1q` trunks (`native vlan 1`, allowed VLANs `10,20,30,40,50,99,254`).
- `show logging`: Syslog enabled (`0` drops/overruns), HSRP transitions to `Active` on `Vl10`/`Vl99`, OSPF `FULL` adjacencies on `Vlan254`, no `err-disabled` or violations.
- `show startup-config`: Confirmed `4694 bytes` saved in NVRAM matching `running-config`.

### CCNA Exam Takeaways / Traps
- Always check platform/image support with `?` before assuming full Catalyst IOS syntax (`storm-control` multicast/action/IPv6 RA Guard vary by IOS train and simulator).
- Sticky MAC addresses remain `0` (`CurrentAddr = 0`) until access ports transition to `up/up` with connected endpoints.
- `show log` is ambiguous on `12.2(37)SE1`; use `show logging`, and confirm `startup-config` persistence after `wr`.

