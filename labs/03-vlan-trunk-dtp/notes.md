# Mësimi 03 — VLAN-et, 802.1Q Trunking & DTP

## Çfarë problemi zgjidh (analogji e thjeshtë)
Imagjino një ndërtesë me disa zyra ku mesazhet e brendshme të një zyre duhet të qëndrojnë aty, ndërsa mes dy kateve kalon një kabllo i vetëm me zarfe të etiketuara sipas zyrës. VLAN-et ndajnë trafikun brenda switch-it pa pasur nevojë për switch-a të veçantë fizikë, ndërsa 802.1Q trunk-u lejon kalimin e shumë VLAN-eve mbi një lidhje të vetme fizike mes switch-eve.

## Teoria
- Tabela MAC dhe flooding: Switch-i mëson adresën burimore MAC (Source MAC) dhe e lidh me portën hyrëse dhe VLAN-in; kur destinacioni MAC nuk është në tabelë ose është broadcast, korniza dërgohet (flood) në të gjitha portat aktive të të njëjtit VLAN, përveç portës hyrëse.
- Portat access vs 802.1Q trunk: Portat access mbajnë trafik pa tag (untagged) për një VLAN të vetëm; portat trunk me 802.1Q mbajnë trafik për shumë VLAN-e duke etiketuar (tag) kornizat, ndërsa Native VLAN udhëton pa tag (untagged).
- Native VLAN dhe mismatch: Kur të dy skajet e një trunk-u nuk kanë të njëjtin Native VLAN (p.sh. Native VLAN 20 në njërën anë dhe Native VLAN 1 në tjetrën), kornizat e paetiketuara trajtohen si të VLAN-it të gabuar në anën tjetër, duke sjellë ngatërresë trafiku, rrezik sigurie dhe njoftime për native VLAN mismatch.
- DTP (Dynamic Trunking Protocol): Negocion gjendjen trunk/access mes portave; dy porta në dynamic auto nuk formojnë trunk. Konfigurimi i qartë (switchport mode trunk / access) shmang pasigurinë.
- Portat e papërdorura: Vendosen në switchport mode access, caktohen në një VLAN të papërdorur dhe mbyllen me shutdown.

## Pse e bëjmë kështu
- Pse ndajmë portat në VLAN-e (si VLAN 10, 20, 30): Që broadcast-et dhe trafiku i një grupi pajisjesh të mos përhapen pa nevojë te të tjerët.
- Pse përdorim 802.1Q trunk: Që të kalojmë shumë VLAN-e mes switch-eve pa shtuar kabllo të veçanta për çdo VLAN, duke kontrolluar Native VLAN-in dhe VLAN-et e lejuara (si 10,20,30 te Fa0/10 drejt WLC-HQ-01).
- Pse konfigurojmë qartë dhe mbyllim portat e lira: Për të shmangur negociimin e padëshiruar të DTP-së dhe për të ulur rrezikun në portat e papërdorura.

## Topologjia
| Pajisja | Portat | Roli / Konfigurimi i vërejtur | Detaje të VLAN / Trunk |
| :--- | :--- | :--- | :--- |
| Access-Switch-1 | Fa0/1 - Fa0/3 | Access ports | VLAN 10, 20, 30 |
| Access-Switch-1 | Fa0/6 | Trunk | Native VLAN 20 |
| Access-Switch-1 | Gig0/1 - Gig0/2 | Trunks | Native VLAN 1 |
| Dist-Switch-1 | Fa0/10 | Trunk (drejt WLC-HQ-01) | Native VLAN 20, VLAN të lejuara 10,20,30 |
| Dist-Switch-1 | Gig0/2 | Trunk | Native VLAN 1 |

## Konfigurimi
```cisco
configure terminal
! Krijon VLAN-et e përdorura në lab
vlan 10
vlan 20
vlan 30
exit
! Shembull porte access në VLAN 10
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit
! Shembull trunk 802.1Q me Native VLAN 20 dhe VLAN të lejuara 10,20,30
interface FastEthernet0/10
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 20
 switchport trunk allowed vlan 10,20,30
exit
! Shembull mbylljeje të portës së papërdorur
interface FastEthernet0/24
 switchport mode access
 switchport access vlan <vlan_i_paperdorur>
 shutdown
end
```

## Verifikimi
```cisco
show mac address-table
show interfaces trunk
show vlan brief
```
Output-i i pritur: tregon adresat MAC të mësuara sipas VLAN-it dhe portës, portat trunk me kapsulim 802.1q, Native VLAN-in dhe VLAN-et e lejuara, si dhe listën e VLAN-eve dhe anëtarësimin e portave.

## Gabimet që hasëm dhe zgjidhja
- Native VLAN mismatch (p.sh. Native VLAN 20 vs 1): Shkakton trajtim të ndryshëm të kornizave të paetiketuara në të dy anët e trunk-ut; zgjidhet duke përdorur të njëjtin Native VLAN në të dyja anët.
- DTP dynamic auto në të dyja anët: Nuk formon trunk; zgjidhet me konfigurim të qartë të modalitetit të portës.

## Pika kyçe për provim
- Flooding i kornizave me destinacion të panjohur/broadcast bëhet vetëm brenda të njëjtit VLAN (pa u kthyer në portën hyrëse).
- Dy porta në dynamic auto nuk formojnë trunk, dhe Native VLAN dërgohet pa tag (untagged) në 802.1Q.

## Pyetje vetëkontrolli
- Çfarë ndodh nëse dy porta të lidhura mes tyre janë të dyja në dynamic auto?
- Pse është problem nëse Native VLAN në njërën anë të trunk-ut është 20 dhe në tjetrën është 1?
- Ku dërgohet një kornizë broadcast kur hyn në një portë access të VLAN 10?