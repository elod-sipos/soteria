# 6. Kali and targets

## Kali

Kali runs in VirtualBox on the admin laptop and gets its own zone without a second cable:

1. A VLAN 50 connection on the laptop's wired interface with no IP, so the laptop itself never joins the attacker zone
2. Kali's network adapter bridged to that VLAN
3. Switch port 8 carrying TRUSTED untagged and ATTACKER tagged
4. A reserved IP for Kali in Kea

```bash
nmcli con add type vlan con-name vlan50 dev <wired-if> id 50 \
      ipv4.method disabled ipv6.method disabled
```

As soon as Kali was up, I tested what it could reach:

| From Kali | Expected |
|---|---|
| Target range | Reachable |
| Internet | Reachable |
| Admin laptop, SIEM, other zones | Blocked and logged |

This is how I found the block rule that had been left set to Pass.

## Metasploitable 2

Metasploitable 2 runs on G1. Because of its age it needs an IDE disk and an e1000 network card. It has a reserved IP and a `clean` snapshot.

After every exercise I roll it back to `clean` and start it again. The snapshot was taken while it was powered off, so a rollback leaves it stopped, and scanning it in that state just reports "host seems down".

Targets have no internet access. A temporary rule is enabled only when one needs updates.

## Admin access

The admin laptop reaches G1 and the targets through one alias (`ADMIN_TARGETS`), so adding a new target only means updating the alias.
