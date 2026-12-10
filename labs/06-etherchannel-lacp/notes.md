# EtherChannel (LACP)
- Verified `Po1(SU)` (`Fa0/1(P)`, `Fa0/2(P)`) on `Dist-Switch-1` and `Dist-Switch-2`.
- Added `Access-Switch-2` with `PC-HR` (VLAN 10) and `PC-SALES` (VLAN 20) and configured `Po2` (`channel-group 2 mode active`, 802.1Q trunk, allowed VLANs `10,20`) on `Fa0/21 - 22` toward `Dist-Switch-1`.
- Resolved `Po2(SD)` from `(s)` (suspended) -> `(I)` (stand-alone) -> `(SU)` with `(P)` after creating VLANs 10/20 on `Access-Switch-2` and enabling `Fa0/21 - 22` on `Dist-Switch-1`.
