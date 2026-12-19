# Lab 23 — Device Hardening, AAA (RADIUS/TACACS+) & WLAN Security

## Theory & CLI
- SSHv2 requires domain name, RSA key pair, ip ssh version 2, and VTY transport input ssh.
- AAA separates Authentication, Authorization, and Accounting. RADIUS (UDP 1812/1813) is common for 802.1X/wireless/network access; TACACS+ (TCP 49) is widely used for granular Cisco device admin/CLI control.
- WLAN Security: WPA2 uses AES/CCMP; WPA3 adds SAE (replacing PSK handshake weaknesses) and strengthens management frame protection. PSK suits simple/guest access; 802.1X/Enterprise + RADIUS provides per-user identity and revocation.

```cisco
conf t
ip domain-name lab.local
crypto key generate rsa modulus 2048
ip ssh version 2
aaa new-model
radius server RAD-SRV-1
 address ipv4 10.65.50.10 auth-port 1812 acct-port 1813
 key RadLabKey#2026
 exit
tacacs server TAC-SRV-1
 address ipv4 10.65.50.11
 key TacLabKey#2026
 exit
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
line vty 0 4
 transport input ssh
 login authentication default
 exit
do sh ip ssh
```
