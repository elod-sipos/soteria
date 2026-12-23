# 1. Firewall and switch

## OPNsense

The firewall is a Fujitsu Futro S930 thin client (AMD GX-424CC, 16 GB RAM, 32 GB SSD) with an Intel I340-T4 4-port network card.

**Interfaces**
- igb0: WAN, using DHCP from my home router. The lab uses a different address range from my home network, after the two overlapped early on and caused routing problems
- igb1: trunk to the switch, with a VLAN interface for each zone (10, 20, 30, 50, 60). The untagged network is used for management
- igb2: ATTACK zone, connected directly to G1

**Services**
- Kea DHCP on every zone, with reservations outside the pool for fixed devices
- Unbound DNS with DNSSEC and the same blocklists as Pi-hole, acting as the backup resolver
- NTP for every zone that needs it

**Rules**

Every host and port group is defined as an alias (`ADMIN_LAPTOP`, `WAZUH`, `HONEYPOT`, `HONEYPOT_PORTS`, `RFC1918`...). Early on, a typo in a raw IP address silently broke a rule, so I use aliases for everything now.

Each zone follows the same order:

```
specific allows          ZONE_DNS, ZONE_NTP, ADMIN_TO_...
ZONE_TO_HONEYPOT         logged, decoy ports only
ZONE_BLOCK_PRIVATE       logged
ZONE_INTERNET            only where allowed
ZONE_BLOCK_ALL           logged
```

Default block rules are logged because Wazuh alerts on them. Default pass rules aren't, since they only added noise. Logs are sent to Wazuh over syslog.

I build new rules before deleting old ones and check the order before applying, after a misplaced rule once locked me out of every admin interface.

## Switch

TP-Link TL-SG108E.

| Port | Device | VLANs |
|---|---|---|
| 1 | Firewall trunk | All tagged, management untagged |
| 2 | Recovery port | Management untagged |
| 3 | G3 | SIEM |
| 4 | Mirror to the Suricata adapter on G3 | |
| 5 | Honeypot | ISOLATED |
| 6 | NAS | STORAGE |
| 7 | Personal PC | TRUSTED |
| 8 | Admin laptop | TRUSTED untagged, ATTACKER tagged |

Every device port is mirrored in both directions to port 4. The firewall port is left out on purpose, otherwise all traffic passing through the firewall would be copied twice.
