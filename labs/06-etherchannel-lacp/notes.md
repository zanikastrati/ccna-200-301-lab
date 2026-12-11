# Lab 06 — EtherChannel (LACP)

## Why We Did This Lab
Two separate links between switches cannot both forward traffic for the same VLAN without creating a loop unless bundled into an **EtherChannel**. Bundling links into a single logical `Port-channel` increases aggregate capacity, provides fast failover if one cable fails, and uses **LACP (`mode active`)** to negotiate link aggregation safely.

## Connections & Ports Configured
- **Po1 (`LACP`)**: `Dist-Switch-1` (`Fa0/1 - Fa0/2`) <-> `Dist-Switch-2` (`Fa0/1 - Fa0/2`) — verified as `Po1(SU)` with member ports `(P)`.
- **Po2 (`LACP mode active`)**: `Dist-Switch-1` (`Fa0/21 - Fa0/22`) <-> `Access-Switch-2` (`Fa0/21 - Fa0/22`) — configured as 802.1Q trunk allowing VLANs `10,20`, verified as `Po2(SU)` with `Fa0/21(P)` and `Fa0/22(P)`.
- **Access-Switch-2 Host Ports**: `Fa0/1` -> `PC-HR` (`FastEthernet0`, VLAN 10 `STAFF`, PortFast + BPDU Guard); `Fa0/2` -> `PC-SALES` (`FastEthernet0`, VLAN 20 `IT`, PortFast + BPDU Guard).

## Process & Concrete Examples (Live Troubleshooting of `Po2`)
1. **LACP Active Negotiation**: Configuring `channel-group 2 mode active` on `Fa0/21 - Fa0/22` on both `Access-Switch-2` and `Dist-Switch-1` initiates LACP negotiation and bundles matching links into `Port-channel2`.
2. **Example — Real State Progression Observed on `Po2`**:
   - **Initial `(SD)` with ports `(s)` (suspended)**: `Access-Switch-2` did not yet have `vlan 10` and `vlan 20` defined in its VLAN database while trunk settings were being applied, suspending LACP bundling.
   - **Intermediate `(SD)` with ports `(I)` (stand-alone)**: After adding `vlan 10` (`STAFF`) and `vlan 20` (`IT`) on `Access-Switch-2`, `Fa0/21` and `Fa0/22` moved to `(I)` (stand-alone) awaiting active LACP negotiation from `Dist-Switch-1`.
   - **Final `(SU)` with ports `(P)` (Layer 2 in use & bundled)**: After configuring `Fa0/21 - Fa0/22` on `Dist-Switch-1` with `channel-group 2 mode active`, `no shutdown`, and matching 802.1Q trunk / allowed VLANs `10,20`, `show etherchannel summary` confirmed `Po2(SU)` with `Fa0/21(P)` and `Fa0/22(P)`.

## Verification Commands
- `show etherchannel summary`
- `show interfaces port-channel 2`
- `show vlan brief`

## Tricks & Quick Recall
- **EtherChannel Trick**: Bundles parallel physical links into **one logical pipe** (Port-channel / Po1, Po2) so STP treats them as a single link with combined bandwidth.
- **LACP Modes (ctive / passive)**: ctive + active or ctive + passive negotiates LACP (passive + passive never starts negotiation). All member ports must match speed, duplex, trunk/access mode, and allowed/native VLANs.
- **Verify**: show etherchannel summary, show interfaces port-channel <n>.
