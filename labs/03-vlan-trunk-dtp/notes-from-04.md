# Lab 04 — VLANs, 802.1Q Trunking & DTP

## Why We Did This Lab
A single flat Layer 2 broadcast domain forces every host to process broadcast/unknown traffic from every other host and lacks departmental isolation. **VLANs** segment Layer 2 broadcast domains, **802.1Q trunks** carry multiple VLANs across inter-switch links over shared cabling, and checking **DTP** prevents unintended trunk negotiation or mismatched trunk states.

## Connections & Ports Involved
- **Access-Switch-1**: `Fa0/1 - Fa0/3` (access ports in VLANs `10`, `20`, `30`), `Fa0/6` (trunk, Native VLAN `20`), `Gig0/1 - Gig0/2` (trunks, Native VLAN `1`).
- **Dist-Switch-1**: `Fa0/10` (trunk, Native VLAN `20`, allowed VLANs `10,20,30`), `Gig0/2` (trunk, Native VLAN `1`).
- **Access-Switch-2**: `Fa0/1` -> `PC-HR` (access VLAN `10` `STAFF`), `Fa0/2` -> `PC-SALES` (access VLAN `20` `IT`), `Po2` (`Fa0/21 - Fa0/22`, 802.1Q trunk, allowed VLANs `10,20`).

## Process & Concrete Examples
1. **MAC Table Learning & Flooding**: When a frame arrives on an access port, the switch records `(Source MAC, Ingress Port, VLAN)` in the MAC address table. If the destination MAC is unknown or is a broadcast (`ffff.ffff.ffff`), the switch floods it out all other active ports **in that same VLAN** (never back out the receiving port).
2. **Access vs. 802.1Q Trunk**: Access ports carry untagged frames for one VLAN. Trunk ports tag frames with an 802.1Q VLAN tag—except the **Native VLAN**, which is sent untagged on 802.1Q links.
3. **Example — Native VLAN Mismatch (`Native VLAN 20` vs `Native VLAN 1`)**: If Switch A treats VLAN `20` as untagged (Native) on a trunk while Switch B treats VLAN `1` as Native, untagged frames sent by one side are interpreted in a different VLAN on the other side, causing misdirected traffic and CDP native VLAN mismatch messages. Both ends must match.
4. **Example — DTP Negotiation**: Two ports set to `dynamic auto` will **not** negotiate a trunk (`n-access` / access remains active). Explicitly configuring `switchport mode trunk` or `switchport mode access` removes negotiation ambiguity.
5. **Unused Ports**: Unused ports should be set to `switchport mode access`, assigned to an unused VLAN, and shut down (`shutdown`).

## Verification Commands
- `show mac address-table`
- `show interfaces <intf> switchport`
- `show interfaces trunk`
- `show vlan brief`

## Tricks & Quick Recall
- **Trunk & VLAN Discipline**: Always set explicit switchport mode trunk and switchport trunk allowed vlan instead of leaving ports to guess via DTP.
- **Router-on-a-Stick / SVI Trick**: Inter-VLAN traffic needs a Layer 3 gateway per VLAN (subinterface with encapsulation dot1Q <id> or L3 interface Vlan<id>).
- **Verify**: show interfaces trunk, show vlan brief, show ip interface brief.
