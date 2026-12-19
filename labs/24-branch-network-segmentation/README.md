# Lab 24 — Branch Network Segmentation (NAT, DHCP, Guest ACL)

## 1. Çfarë problemi zgjidh?
Segmentimi i një rrjeti me shumë degë me DHCP të centralizuar, routing mes degëve, izolim të rreptë për VLAN 40 (Guest) dhe dalje NAT drejt internetit (8.8.8.8).

## 2. Ndryshimet kryesore
- Shtuar static routes te Edge-Router për 192.168.20.0/24 dhe 192.168.30.0/24.
- Shtuar ACL-GUEST-ISOLATION për bllokimin e 10.65.0.0/16, 172.16.0.0/12 dhe 192.168.0.0/16 nga 10.65.40.0/24.
- Përfshirë 10.65.40.0/24 te NAT_TRAFFIC dhe zhvendosur NAT overload te GigabitEthernet0/2.
- Hequr / pastruar lidhjen e gabuar të NAT overload nga GigabitEthernet0/1 dhe shënuar SVI Vlan40 te Edge-Router për çaktivizim [DUHET KONFIRMUAR].

## 3. Rezultatet e ping-ave
- PC-F2-MGMT -> 192.168.10.11: 0% loss
- PC-F2-MGMT -> 192.168.20.11: 25% loss
- PC-F2-MGMT -> 192.168.20.12: 25% loss
- PC-F2-MGMT -> 192.168.30.11: 100% loss
- PC-GUEST -> 8.8.8.8: 0% loss
- PC-GUEST -> 192.168.10.11: Bllokuar
- PC-GUEST -> 10.65.99.1: Bllokuar

## 4. Konfigurimi
~~~cisco
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.1.1
ip route 192.168.30.0 255.255.255.0 10.0.1.1
ip access-list standard NAT_TRAFFIC
 permit 10.65.40.0 0.0.0.255
exit
no ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/1 overload
ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/2 overload
ip access-list extended ACL-GUEST-ISOLATION
 deny ip 10.65.40.0 0.0.0.255 10.65.0.0 0.0.255.255
 deny ip 10.65.40.0 0.0.0.255 172.16.0.0 0.0.15.255
 deny ip 10.65.40.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip 10.65.40.0 0.0.0.255 any
exit
end
write memory
~~~

## 5. Verifikimi
~~~cisco
show ip route
show ip nat translations
show ip nat statistics
show access-lists ACL-GUEST-ISOLATION
~~~
