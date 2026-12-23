# Architecture

How the lab is laid out and why it was set up this way.

[![Soteria network diagram](../assets/network.svg)](../assets/network-large.png?raw=true)

*Click the diagram to open it full size.*

## Physical layout

The firewall has four ports:

| Port | Use |
|---|---|
| igb0 | WAN, to my home router |
| igb1 | Trunk to the switch, carrying every VLAN |
| igb2 | ATTACK zone, cabled directly to G1 |
| igb3 | Spare |

The switch handles VLAN separation and port mirroring but doesn't route anything. G3 has a USB network adapter connected to the mirror port with no IP address, so Suricata can listen on it but nothing on the network can reach it.

My laptop is connected to a single switch port carrying two VLANs: TRUSTED untagged for admin work and ATTACKER tagged for the Kali VM. The firewall treats them as two separate networks even though they share a cable.

## Zones

| Zone | VLAN | Devices |
|---|---|---|
| TRUSTED | 10 | Admin laptop, personal PC |
| SIEM | 20 | G3, Wazuh, Suricata, Pi-hole, switch management |
| ISOLATED | 30 | Honeypot |
| ATTACK | Dedicated port | G1 and vulnerable VMs |
| ATTACKER | 50 | Kali |
| STORAGE | 60 | NAS |
| Management | Untagged | Recovery port only |

Every fixed device has a DHCP reservation outside the dynamic pool, so a DHCP client can never be given an address that belongs to a server.

## Firewall rules

Each zone's rules follow the same order:

1. Specific allows, written with aliases (named groups of hosts and ports) rather than raw IPs
2. A logged block of all private networks, so zones can't reach each other unless a rule above allows it
3. Internet access, for zones that need it
4. A logged block of everything else

| From / To | TRUSTED | SIEM | ISOLATED | ATTACK | ATTACKER | STORAGE | Internet |
|---|---|---|---|---|---|---|---|
| TRUSTED | | Admin laptop only | Admin laptop only + decoy ports | Admin laptop only | No | No | Yes |
| SIEM | No | | Decoy ports | No | No | SMB | Web only |
| ISOLATED | No | Wazuh agent only | | No | No | No | No |
| ATTACK | No | No | Decoy ports | | No | No | No |
| ATTACKER | No | No | No | Yes | | No | Yes |
| STORAGE | No | No | Decoy ports | No | No | | No |

Zones also get DNS and NTP from the firewall where needed. Temporary rules, such as letting a target download updates, are kept disabled and only switched on when needed.

## DNS and time

Clients use Pi-hole first and the firewall second. Pi-hole forwards to Unbound on the firewall, which validates with DNSSEC and runs the same blocklists, so DNS keeps working and stays filtered when G3 is off.

Every machine syncs its clock from the firewall. Wazuh matches events up by timestamp, so the clocks have to agree.

## Monitoring

Three layers feed into Wazuh:

| Layer | Sees | Doesn't see |
|---|---|---|
| Firewall logs | Every pass and block between zones | The content of allowed connections |
| Suricata | Traffic content: exploits, scanner signatures, attack responses | Traffic that doesn't cross the switch, encrypted payloads |
| Agents and honeypot | Activity on the host: logins, commands | Hosts without an agent |

No single layer sees everything. When I connected to Metasploitable's open root shell, the firewall logged a normal allowed connection, and only Suricata saw root's user ID in the response.

## Admin access

Only the admin laptop can reach the management interfaces of the firewall, Proxmox, Wazuh, Pi-hole, the switch and the honeypot's real SSH. The honeypot's real SSH runs on a non-standard port with key-only login and root login disabled. An untagged recovery port on the switch is always reachable through OPNsense's anti-lockout rule, so a bad rule change can be undone with a cable.

## Design decisions

**Targets on a dedicated firewall port.** The vulnerable VMs are the most likely thing in the lab to be compromised. Keeping them on their own port means their traffic never shares the switch, and a VLAN mistake can't expose them.

**Suricata on a mirror rather than inline.** If Suricata fails, the network keeps running. It also let me see the alert volume and tune noise before considering any blocking. The downside is that some traffic is seen twice (see [Suricata tuning](../detections/suricata/README.md)).

**Honeypot reachable from every zone.** Nothing legitimate uses the honeypot, so any connection to it is worth an alert, and Cowrie records every password and command. It sits in ISOLATED and can only talk to Wazuh, but every zone except ATTACKER can reach its SSH and Telnet decoy ports. Anyone scanning from a compromised machine in any zone will find it. I chose this broad setup because the most likely compromise on a home network is a PC rather than an IoT device.

ATTACKER is excluded so normal Kali exercises don't trigger it, and a disabled rule is switched on when I want to test it. It isn't exposed to the internet, as I didn't want to attract real attackers onto my home connection.

**Backup honeypot alert on the firewall.** Wazuh alerts on any allowed connection to the honeypot's ports, so attempts are still caught if the Pi is down or has been tampered with.

**Suppressing noise per host.** When a Suricata signature was noisy, I suppressed it only for the hosts where it's expected. Disabling it completely would have meant losing that detection for every other machine too.
