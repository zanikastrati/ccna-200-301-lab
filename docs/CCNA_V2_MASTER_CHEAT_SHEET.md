# Master CCNA 200-301 v2.0 Command Cheat Sheet (A-Z)

## 1. Basic Device Configuration, Passwords, Banner & Line Hardening

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `enable`<br>`configure terminal`<br>`hostname BR-DSW1` | Sets the unique device name in the CLI prompt. Changing the hostname is also a prerequisite for generating RSA keys. |
| `no ip domain-lookup` | Prevents the 30-second timeout when typing a command incorrectly (stops the device from trying to resolve the typo via DNS). |
| `service password-encryption`<br>`enable secret <Password>` | `service password-encryption` obscures plain-text passwords (Type 7 — reversible). `enable secret` uses a strong hash (Type 5/8/9) and always overrides `enable password`. |
| `banner motd # Unauthorized Access Prohibited #` | Legal warning message. `#` is the delimiting character (any character not present inside the message text can be used). |
| `line console 0`<br>`logging synchronous`<br>`exec-timeout 5 0`<br>`login local` | `logging synchronous` prevents syslog messages from interrupting typed commands. `exec-timeout 5 0` closes idle sessions after 5 minutes. |
| `copy running-config startup-config` (or `wr`) | **Trap:** All changes are stored in RAM (`running-config`). Without saving, changes are lost on `reload`. |

---

## 2. SSH, RSA Keys, SCP/SFTP & AAA (RADIUS/TACACS+)

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `ip domain-name branch2f.local`<br>`username admin privilege 15 secret <Pass>` | Mandatory prerequisites for SSH. Always use `secret` instead of `password` for secure hashing. |
| `crypto key generate rsa modulus 2048`<br>`ip ssh version 2`<br>`ip ssh time-out 60`<br>`ip ssh authentication-retries 3` | **Trap:** SSHv2 requires modulus >= 768 bits (industry/exam standard is **2048 bits**). Telnet (`transport input telnet`) transmits credentials in plain text. |
| `line vty 0 15`<br>`transport input ssh`<br>`login local` | Blocks Telnet and allows SSH only on virtual terminal lines. (In Packet Tracer, configure `line vty 0 4` and `line vty 5 15` separately if required.) |
| `aaa new-model`<br>`radius server RAD-SRV-1`<br>`address ipv4 10.65.50.10 auth-port 1812 acct-port 1813`<br>`key <Key>` | Enables AAA. **RADIUS** uses UDP (1812/1813), combines Authentication + Authorization, and encrypts only the password. |
| `tacacs server TAC-SRV-1`<br>`address ipv4 10.65.50.11`<br>`key <Key>` | **TACACS+** uses TCP port 49, separates A-A-A (Authentication, Authorization, Accounting), and encrypts **the entire packet**. |
| `aaa authentication login default group tacacs+ local`<br>`aaa authorization exec default group tacacs+ local` | The `local` fallback is critical: if the TACACS+/RADIUS server is unreachable, engineers can still log in with the local database and avoid lockout. |
| `ip scp server enable` | **v2.0:** Enables SCP (Secure Copy) over SSH (TCP 22) for encrypted transfer of IOS images and configurations (replaces insecure TFTP/FTP). |

---

## 3. VLANs, 802.1Q Trunking, DTP & Native VLAN Hardening

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `vlan 10`<br>`name Data-Users` | Creates the VLAN in the local VLAN database. |
| `interface range f0/3 - 10`<br>`switchport mode access`<br>`switchport access vlan 10`<br>`switchport nonegotiate` | Configures host access ports. `nonegotiate` disables DTP (mitigates **VLAN Hopping** via Switch Spoofing). |
| `interface g0/2`<br>`switchport trunk encapsulation dot1q`<br>`switchport mode trunk`<br>`switchport trunk native vlan 999`<br>`switchport trunk allowed vlan 10,20,99`<br>`switchport nonegotiate` | **Trap:** L3 switches (such as 3560) require `encapsulation dot1q` before `mode trunk`. Native VLAN must match on both ends and differ from VLAN 1 (mitigates Double-Tagging). |
| `interface range f0/11 - 24`<br>`switchport mode access`<br>`switchport access vlan 999`<br>`shutdown` | Security best practice: unused ports are administratively shut down and assigned to a blackhole VLAN. |

---

## 4. Spanning Tree Protocol (PVST+, Rapid PVST+, PortFast, BPDU Guard, Root Guard)

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `spanning-tree mode rapid-pvst` | Enables Rapid PVST+ (802.1w) with sub-second convergence (port states: *Discarding, Learning, Forwarding*). |
| `spanning-tree vlan 10,20,99 priority 24576`<br>*(or `root primary` / `root secondary`)* | **Trap:** Priority must be a multiple of **4096** (default: 32768). Extended System ID adds the VLAN ID to the base priority. |
| `interface f0/3`<br>`spanning-tree portfast`<br>`spanning-tree bpduguard enable` | **PortFast** transitions edge ports directly to Forwarding. **BPDU Guard** places the port into `err-disabled` if an unauthorized switch (rogue) sends a BPDU. |
| `interface f0/2`<br>`spanning-tree guard root` | Applied on Designated ports (downlinks toward access switches). Places the port in *root-inconsistent* state if a superior BPDU is received, preventing Root Bridge hijacking. |
| `interface g0/2`<br>`spanning-tree cost 20` | Modifies path cost to influence Root Port selection (10M=100, 100M=19, 1G=4, 10G=2). |

---

## 5. EtherChannel (LACP & PAgP)

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `interface range f0/21 - 22`<br>`channel-group 2 mode active` | **LACP (IEEE 802.3ad):** `active` + `active` or `active` + `passive` = bundled. `passive` + `passive` = **NO**. |
| `interface range f0/21 - 22`<br>`channel-group 2 mode desirable` | **PAgP (Cisco):** `desirable` + `desirable`/`auto` = bundled. `auto` + `auto` = **NO**. |
| `channel-group 2 mode on` | **Static:** Does not negotiate. `on` paired with `active`/`desirable` fails and creates loop risk. |
| `interface Port-channel 2`<br>`switchport mode trunk`<br>`switchport trunk allowed vlan 10,20` | **Trap:** All member interfaces must match: speed, duplex, access/trunk mode, allowed VLANs, and native VLAN. |

---

## 6. Layer 2 Security (Port Security, DHCP Snooping, DAI, Storm Control, IPv6 RA Guard)

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `interface f0/3`<br>`switchport mode access`<br>`switchport port-security`<br>`switchport port-security maximum 2`<br>`switchport port-security mac-address sticky`<br>`switchport port-security violation restrict` | `sticky` saves learned MAC addresses into running-config (`wr` persists them across reload). `restrict` drops frames, increments violation counter, and sends syslog (`shutdown` puts port into `err-disabled`). |
| `ip dhcp snooping`<br>`ip dhcp snooping vlan 10,20,30`<br>`no ip dhcp snooping information option`<br>`interface g0/2`<br>`ip dhcp snooping trust` | Mitigates Rogue DHCP Servers. **Trap:** `no ip dhcp snooping information option` (Option 82) is critical on switches without DHCP Relay, otherwise client packets may be dropped. |
| `ip arp inspection vlan 10,20,30`<br>`interface g0/2`<br>`ip arp inspection trust` | **DAI** mitigates ARP Spoofing/MITM using the DHCP Snooping Binding Table. **Trap:** Uplink/trunk ports MUST be configured as `trusted`. |
| `interface f0/3`<br>`storm-control broadcast level 10.00`<br>`storm-control action shutdown` | **v2.0:** Protects switch CPU and link bandwidth from Broadcast/Multicast storms (configured by percentage or pps). |
| `ipv6 nd raguard policy HOST-POLICY`<br>`device-role host`<br>`interface f0/3`<br>`ipv6 nd raguard attach-policy HOST-POLICY` | **v2.0:** Blocks Router Advertisement (RA) messages from unauthorized hosts (mitigates IPv6 Rogue RA / MITM attacks). |

---

## 7. Inter-VLAN Routing (ROAS & L3 SVI) & FHRP (HSRP & VRRP)

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `interface g0/0.10`<br>`encapsulation dot1q 10`<br>`ip address 10.65.10.1 255.255.255.0` | **Router-on-a-Stick (ROAS):** Physical interface `g0/0` must have `no shutdown` and no IP address assigned. |
| `ip routing`<br>`interface Vlan10`<br>`ip address 10.65.10.2 255.255.255.0`<br>`no shutdown` | **Layer 3 Switch SVI:** Without global `ip routing`, the switch will not route packets between VLANs. |
| `interface Vlan10`<br>`standby version 2`<br>`standby 10 ip 10.65.10.1`<br>`standby 10 priority 110`<br>`standby 10 preempt` | **HSRP (Cisco):** `standby version 2` supports groups 0-4095 and IPv6. **Trap:** `preempt` is disabled by default (must be configured manually to allow a higher-priority router to reclaim Active role). |
| `interface Vlan10`<br>`vrrp 10 ip 10.65.10.1`<br>`vrrp 10 priority 110` | **VRRP (IEEE/Standard):** `preempt` is **enabled** by default. Uses *Master* / *Backup* roles. |

---

## 8. Static Routing, Floating Static Routes & OSPFv2 / OSPFv3

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `ip route 0.0.0.0 0.0.0.0 10.65.254.1`<br>`ip route 0.0.0.0 0.0.0.0 10.65.254.5 250` | **Default & Floating Static:** The second route uses Administrative Distance `250` (higher than OSPF=110 or static=1), acting as a backup route. |
| `router ospf 1`<br>`router-id 2.2.2.2`<br>`passive-interface default`<br>`no passive-interface Vlan254`<br>`network 10.65.10.0 0.0.0.255 area 0` | **OSPFv2:** Uses **Wildcard Mask** (not Subnet Mask). `passive-interface default` preventsello packets from being sent toward host subnets. |
| `interface g0/0`<br>`ip ospf 1 area 0`<br>`ip ospf priority 255` | Direct interface-level activation. `priority 0` excludes the router from DR/BDR election; `priority 255` makes it the top DR candidate. |
| `ipv6 unicast-routing`<br>`ipv6 router ospf 1`<br>`router-id 1.1.1.1`<br>`interface g0/0`<br>`ipv6 ospf 1 area 0` | **OSPFv3 (IPv6):** Has no `network` command — enabled **only** under interfaces. Requires a 32-bit `router-id` (IPv4 format). |

---

## 9. Standard, Extended & Named ACLs

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `ip access-list standard MGMT-VTY-ACL`<br>`permit 10.65.99.0 0.0.0.255`<br>`deny any` | **Standard ACL (1-99):** Filters only **Source IP**. Placed as **close to destination** as possible (or on VTY). Implicit `deny any` is always at the end. |
| `line vty 0 15`<br>`access-class MGMT-VTY-ACL in` | **Trap:** For Control Plane (VTY/SSH), use **`access-class`**, NOT `ip access-group`. |
| `ip access-list extended GUEST-ISOLATE`<br>`deny ip 10.65.40.0 0.0.0.255 10.65.0.0 0.0.255.255`<br>`permit ip any any` | **Extended ACL (100-199):** Filters Source/Dest IP, protocol, and ports. Placed as **close to source** as possible to conserve bandwidth. |
| `interface Vlan40`<br>`ip access-group GUEST-ISOLATE in` | For Data Plane (traffic transiting an interface), use **`ip access-group`**. |

---

## 10. IP Services (DHCP Server/Relay, PAT/NAT, DNS, Syslog, SNMP, PoE/TDR)

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `ip dhcp excluded-address 10.65.10.1 10.65.10.10`<br>`ip dhcp pool DATA`<br>`network 10.65.10.0 255.255.255.0`<br>`default-router 10.65.10.1`<br>`dns-server 8.8.8.8` | Configures the router as a DHCP Server. |
| `interface Vlan10`<br>`ip helper-address 10.65.50.10` | **DHCP Relay:** Converts client DHCP Broadcasts into Unicast packets forwarded to the centralized DHCP server. |
| `interface g0/0` -> `ip nat inside`<br>`interface g0/1` -> `ip nat outside`<br>`ip nat inside source list 1 interface g0/1 overload` | **PAT (NAT Overload):** `overload` allows multiple private IPs to share one public IP using distinct TCP/UDP port numbers. |
| `logging host 10.65.50.20`<br>`logging trap informational`<br>`service timestamps log datetime msec` | **Syslog (UDP 514):** Severity levels 0-7 (*Emerg, Alert, Crit, Err, Warn, Notice, Info, Debug*). |
| `power inline auto` *(or `never`)*<br>`test cable-diagnostics tdr interface f0/1`<br>`show cable-diagnostics tdr interface f0/1` | **v2.0 (PoE & TDR):** Manages inline power for APs/IP Phones. **TDR** detects opens or shorts in copper cabling and reports approximate distance in meters. |

---

## 11. IPv6 Addressing, SLAAC, DHCPv6 & IPv6 ACLs

| Step & Cisco IOS Command | Explanation & Exam Traps |
| :--- | :--- |
| `ipv6 unicast-routing` | **Trap:** Without this global command, the router will not route IPv6 packets or send RA (Router Advertisement) messages. |
| `interface g0/0`<br>`ipv6 address 2001:DB8:65:10::1/64`<br>`ipv6 address FE80::1 link-local` | Assigns a Global Unicast Address (GUA) and a clean Link-Local address (used for next-hop and OSPF/EIGRP peering). |
| `ipv6 address 2001:DB8:65:10::/64 eui-64` | Automatically generates the 64-bit Interface ID by inserting `FFFE` into the MAC address and flipping the 7th (U/L) bit. |
| `ipv6 access-list V6-BLOCK-TELNET`<br>`deny tcp any any eq 23`<br>`permit ipv6 any any`<br>`interface g0/0`<br>`ipv6 traffic-filter V6-BLOCK-TELNET in` | **Trap:** IPv6 uses **`ipv6 traffic-filter`** instead of `ip access-group`. IPv6 ACLs include implicit `permit icmp any any nd-na/nd-ns` before the implicit `deny any`. |

---

## 12. Complete Verification & Troubleshooting `show` / `debug` Commands

| Cisco IOS Command | What It Verifies / When to Use It |
| :--- | :--- |
| `show ip interface brief` / `show ipv6 interface brief` | `up/up` status (Layer 1 / Layer 2) and interface IP addresses. |
| `show interfaces trunk` | Trunking ports, Native VLAN, and allowed/active VLANs. |
| `show spanning-tree summary` / `show spanning-tree vlan 10` | Root Bridge identity, port roles (Root/Desg/Altn), and port states. |
| `show etherchannel summary` | Flags: `(SU)` = L2 in use; `(P)` = bundled; `(I)` = stand-alone; `(s)` = suspended. |
| `show ip dhcp snooping binding` / `show ip arp inspection` | IP-MAC-VLAN-Port binding table and DAI drop statistics. |
| `show standby brief` / `show vrrp brief` | Active/Standby (or Master/Backup) state, priority, and Virtual IP (VIP). |
| `show ip route` / `show ip ospf neighbor` | Routing table entries and OSPF neighbor states (`FULL/DR`, `FULL/BDR`, or `FULL/-`). |
| `show access-lists` | Hit counters (`matches`) for every ACE inside each ACL. |
| `show cdp neighbors detail` / `show lldp neighbors detail` | Directly connected neighbors, local/remote ports, and management IP addresses. |
| `undebug all` (or `u all`) | Disables all active `debug` processes (leaving debug on in production can spike router CPU). |
