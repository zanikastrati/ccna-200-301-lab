# STP / Rapid PVST+ (RSTP)
- Verified `rstp` on `Access-Switch-1` and `Dist-Switch-1`.
- `Dist-Switch-1` verified as Root Bridge on VLAN 10; `Access-Switch-1` forwards via Root Port `Gi0/1`.
- Root Bridge election uses lowest Bridge ID (Priority + extended system ID, then lowest MAC).
- Aligning Root Bridge with HSRP Active avoids suboptimal L2/L3 forwarding paths.
- `spanning-tree portfast` speeds up access port forwarding for end hosts (never on inter-switch links); `spanning-tree bpduguard enable` puts ports receiving BPDUs into `err-disabled` (recover after removing rogue switch via `shutdown` then `no shutdown`).
