# Mësimi 02 — Konfigurimet Bazike të Pajisjeve

## Çfarë problemi zgjidh (analogji e thjeshtë)
Imagjino një ekip punonjësish ku çdo pajisje ka emrin e saj të qartë, portat e saj të emërtuara ose të çaktivizuara kur nuk duhen, dhe qasjen bazë të menaxhimit (`console` / `vty`) të hapur. Konfigurimi bazik shmang ngatërrimin mes pajisjeve dhe jep një pikënisje të pastër para vendosjes së protokolleve të rrjetit.

## Teoria
- `hostname`: Vendos emrin unik të pajisjes në prompt (p.sh. `Edge-Router`, `Dist-Switch-1`, `Dist-Switch-2`, `Access-Switch-1`, `Access-Switch-2`).
- Ndërfaqet `routed` (`no switchport` / `GigabitEthernet` në router) vs ndërfaqet `switchport` (`access` / `trunk` / `shutdown`): Ndërfaqet e rrugëzimit mbajnë adresa IP të nënrrjeteve, ndërsa portat e switch-it përdoren për trafik Layer 2 ose kalojnë në `no switchport` kur duhen si ndërfaqe Layer 3.
- `ip routing`: Aktivizon rrugëzimin IPv4 mes VLAN-eve/ndërfaqeve në switch-at Layer 3 (`Dist-Switch-1` dhe `Dist-Switch-2`).
- `line con 0` dhe `line vty`: Linjat e qasjes lokale (konsolë) dhe në distancë (`vty`), ku në këto konfigurime shfaqet `login` pa fjalëkalim apo `service password-encryption` të aktivizuar.

## Pse e bëjmë kështu
- Emërtimi i qartë (`hostname`) ndihmon të mos ngatërrohen `Dist-Switch-1`, `Dist-Switch-2`, `Access-Switch-1`, `Access-Switch-2` dhe `Edge-Router` gjatë konfigurimit dhe verifikimit.
- Aktivizimi i `ip routing` në `Dist-Switch-1` dhe `Dist-Switch-2` u lejon switch-ave të shpërndarjes të bëjnë rrugëzim mes VLAN-eve (`Vlan10`, `Vlan20`, `Vlan30`) dhe lidhjeve me `Edge-Router`.
- Mbyllja e `interface Vlan1` me `shutdown` në pajisjet e shfaqura shmang përdorimin e VLAN-it default `1` për trafik menaxhimi/rrugëzimi.

## Topologjia
| Pajisja | Roli bazë i vërejtur | IP / Ndërfaqe kyçe nga `running-config` | Veçori bazë të vërejtura |
| :--- | :--- | :--- | :--- |
| `Edge-Router` | Router (`CISCO2911/K9`) | `Gi0/0`: `10.0.0.2/30`, `Gi0/1`: `10.0.1.2/30` (`WAN_CONNECTION_TO_INTERNET`), `Gi0/2`: `8.8.8.1/24`, `Vlan1`: `shutdown` | `ip cef`, `no ipv6 cef`, `line vty 0 4` (`login`) |
| `Dist-Switch-1` | Switch Layer 3 (Distribution) | `Gi0/1` (`no switchport`): `10.0.0.1/30`; `Vlan10`: `192.168.10.2/24`, `Vlan20`: `192.168.20.2/24`, `Vlan30`: `192.168.30.2/24`, `Vlan1`: `shutdown` | `ip routing`, `spanning-tree mode rapid-pvst`, `line vty 0 4` (`login`) |
| `Dist-Switch-2` | Switch Layer 3 (Distribution) | `Gi0/1` (`no switchport`): `10.0.1.1/30`; `Vlan10`: `192.168.10.3/24`, `Vlan20`: `192.168.20.3/24`, `Vlan30`: `192.168.30.3/24`, `Vlan1`: `shutdown` | `ip routing`, `no service dhcp`, `spanning-tree mode rapid-pvst`, `line vty 0 4` (`login`) |
| `Access-Switch-1` | Switch Layer 2 (Access) | `Vlan1`: `shutdown`; portat `Fa0/1-6`, `Fa0/10`, `Gig0/1-2` të konfiguruara | `spanning-tree mode rapid-pvst`, `line vty 0 4` dhe `5 15` (`login`) |
| `Access-Switch-2` | Switch Layer 2 (Access) | `Vlan1`: `shutdown`; `Po2`, `Fa0/1-2`, `Fa0/21-22` të konfiguruara | `spanning-tree mode pvst`, `line vty 0 4` dhe `5 15` (`login`) |

## Konfigurimi
```cisco
configure terminal
! Vendos emrin e pajisjes
hostname <Emri-Pajisjes>
! Aktivizon rrugëzimin IPv4 në switch Layer 3
ip routing
! Shembull ndërfaqeje të mbyllur Vlan1
interface Vlan1
 no ip address
 shutdown
exit
! Konfigurimi bazë i linjës VTY
line vty 0 4
 login
end
```

## Verifikimi
```cisco
show running-config
show ip interface brief
```
Output-i i pritur: shfaqet `hostname`-i i saktë, statusi i ndërfaqeve (`up/up` ose `administratively down/down`), adresat IP të caktuara dhe prezenca e `ip routing` në switch-at e shpërndarjes (`Dist-Switch-1` dhe `Dist-Switch-2`).

## Gabimet që hasëm dhe zgjidhja
- Në konfigurimet e shfaqura vërehet `no service password-encryption` dhe `login` pa fjalëkalim të vendosur në linjat `vty`/`con` (në lab të mbyllur), si dhe `no service dhcp` te `Dist-Switch-2`. Për prodhim ose konfigurim të plotë sigurie, fjalëkalimet vendosen me `<fjalekalimi>` dhe enkriptohen.

## Pika kyçe për provim
- `ip routing` nevojitet në switch-in Layer 3 për të bërë rrugëzim mes nënrrjeteve/VLAN-eve.
- Ndërfaqet `no switchport` funksionojnë si ndërfaqe të rrugëzimit Layer 3 dhe pranojnë direkt komandën `ip address`.

## Pyetje vetëkontrolli
- Çfarë bën komanda `ip routing` në `Dist-Switch-1` dhe `Dist-Switch-2`?
- Pse te `GigabitEthernet0/1` në `Dist-Switch-1` dhe `Dist-Switch-2` përdoret `no switchport`?
- Si tregohet në `running-config` që `interface Vlan1` nuk është aktive?