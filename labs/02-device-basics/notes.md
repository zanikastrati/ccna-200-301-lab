# Lab 02 — Device Basics & Initial Configuration

## Problem Solved (Plain Analogy)
Think of a team where every device has a clear name, unneeded ports are shut down, and basic console/VTY access is configured consistently. Baseline configuration prevents mix-ups between devices and establishes a clean foundation before enabling routing or switching protocols.

## Theory
- `hostname`: Sets a unique device identifier in the CLI prompt (such as `Edge-Router`, `Dist-Switch-1`, `Dist-Switch-2`, `Access-Switch-1`, and `Access-Switch-2`).
- Routed interfaces (`no switchport` or router `GigabitEthernet` interfaces) vs switchports (`access`, `trunk`, `shutdown`): Routed interfaces carry Layer 3 IP subnets directly, whereas switchports handle Layer 2 traffic or move to `no switchport` when Layer 3 point-to-point/routed behavior is needed.
- `ip routing`: Enables IPv4 routing across VLANs and Layer 3 interfaces on multilayer distribution switches (`Dist-Switch-1` and `Dist-Switch-2`).
- `line con 0` and `line vty`: Local console and remote VTY access lines; in the observed lab configurations, `login` is present with `no service password-encryption` and no passwords configured in the closed lab environment.

## Why We Do It This Way
- Clear `hostname` values avoid confusion between `Dist-Switch-1`, `Dist-Switch-2`, `Access-Switch-1`, `Access-Switch-2`, and `Edge-Router` during configuration and verification.
- Enabling `ip routing` on `Dist-Switch-1` and `Dist-Switch-2` allows inter-VLAN routing (`Vlan10`, `Vlan20`, `Vlan30`) and Layer 3 forwarding toward `Edge-Router`.
- Keeping `interface Vlan1` shut down (`no ip address` / `shutdown`) avoids using default VLAN 1 for management or routing.

## Topology
| Device | Observed Role | Key Interfaces / IPs from `running-config` | Observed Baseline Settings |
| :--- | :--- | :--- | :--- |
| `Edge-Router` | Router (`CISCO2911/K9`) | `Gi0/0`: `10.0.0.2/30`, `Gi0/1`: `10.0.1.2/30` (`WAN_CONNECTION_TO_INTERNET`), `Gi0/2`: `8.8.8.1/24`, `Vlan1`: `shutdown` | `ip cef`, `no ipv6 cef`, `line vty 0 4` (`login`) |
| `Dist-Switch-1` | Layer 3 Switch (Distribution) | `Gi0/1` (`no switchport`): `10.0.0.1/30`; `Vlan10`: `192.168.10.2/24`, `Vlan20`: `192.168.20.2/24`, `Vlan30`: `192.168.30.2/24`, `Vlan1`: `shutdown` | `ip routing`, `spanning-tree mode rapid-pvst`, `line vty 0 4` (`login`) |
| `Dist-Switch-2` | Layer 3 Switch (Distribution) | `Gi0/1` (`no switchport`): `10.0.1.1/30`; `Vlan10`: `192.168.10.3/24`, `Vlan20`: `192.168.20.3/24`, `Vlan30`: `192.168.30.3/24`, `Vlan1`: `shutdown` | `ip routing`, `no service dhcp`, `spanning-tree mode rapid-pvst`, `line vty 0 4` (`login`) |
| `Access-Switch-1` | Layer 2 Switch (Access) | `Vlan1`: `shutdown`; `Fa0/1-6`, `Fa0/10`, `Gig0/1-2` configured | `spanning-tree mode rapid-pvst`, `line vty 0 4` and `5 15` (`login`) |
| `Access-Switch-2` | Layer 2 Switch (Access) | `Vlan1`: `shutdown`; `Po2`, `Fa0/1-2`, `Fa0/21-22` configured | `spanning-tree mode pvst`, `line vty 0 4` and `5 15` (`login`) |

## Configuration
```cisco
configure terminal
! Set the device hostname
hostname <Device-Name>
! Enable IPv4 routing on Layer 3 switches
ip routing
! Shut down default VLAN 1 interface
interface Vlan1
 no ip address
 shutdown
exit
! Basic VTY line configuration
line vty 0 4
 login
end
```

## Verification
```cisco
show running-config
show ip interface brief
```
Expected output: Displays the configured `hostname`, interface link/protocol statuses (`up/up` or `administratively down/down`), assigned IP addresses, and `ip routing` active on `Dist-Switch-1` and `Dist-Switch-2`.

## Issues Encountered & Resolution
- The observed lab configurations include `no service password-encryption` and `login` without passwords on VTY/console lines (in a closed lab environment), as well as `no service dhcp` on `Dist-Switch-2`. For production or full security hardening, strong passwords should be set and encrypted.

## Exam Key Takeaways
- `ip routing` is required on a Layer 3 switch to route traffic between VLANs/subnets.
- Interfaces configured with `no switchport` act as Layer 3 routed interfaces and accept direct IP address assignment.

## Self-Check Questions
- What does `ip routing` enable on `Dist-Switch-1` and `Dist-Switch-2`?
- Why is `no switchport` used on `GigabitEthernet0/1` on `Dist-Switch-1` and `Dist-Switch-2`?
- How does `running-config` show that `interface Vlan1` is administratively down?

## Tricks & Quick Recall
- **User EXEC (>) vs. Privileged EXEC (#) vs. Config ((config)#)**: > = *looking through the window*, enable (#) = *keys to inspect/save*, configure terminal ((config)#) = *changing the wiring*.
- **Save Rule**: Running-config lives in *RAM* (olatile); if you forget write memory / copy running-config startup-config, a reboot wipes unsaved changes.
- **Verify**: show running-config, show ip interface brief, write memory.
