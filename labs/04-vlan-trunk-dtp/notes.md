# VLANs, 802.1Q Trunking & DTP
- Source MAC addresses are learned into the MAC table; unknown destination MACs are flooded within the same VLAN (excluding ingress port).
- Access ports carry untagged traffic for a single VLAN; 802.1Q trunk ports carry multiple tagged VLANs plus untagged Native VLAN traffic.
- Native VLAN mismatch across a trunk causes traffic misplacement/security risk and CDP native VLAN mismatch alerts.
- DTP negotiation: two `dynamic auto` ports do not form a trunk; explicit `switchport mode trunk` / `switchport mode access` is preferred in production.
- Unused access ports should be set to `switchport mode access`, assigned to an unused VLAN, and `shutdown`.
