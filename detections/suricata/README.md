# Suricata tuning

Suricata runs the ET Open ruleset, with about 54,000 rules enabled. Where a signature was noisy, I suppressed it only for the hosts where it's expected, so the same activity from anywhere else still alerts.

## Suppressions ([threshold.config](threshold.config))

| Signature | Cause | Suppressed for |
|---|---|---|
| 2033078 | Normal traffic from my personal PC | That PC only |
| 2022973 (Kali hostname in DHCP) | My own Kali VM | My Kali only, any other Kali still alerts |
| 2013504 (APT user agent) | Package updates on the SIEM machines | SIEM zone only, apt from any other zone still alerts |

## Disabled signatures ([disable.conf](disable.conf))

Six signatures that fired constantly on normal lab traffic without adding any value.

## Duplicate traffic

The switch mirrors every device port. When two devices on the switch talk across VLANs, the traffic goes up to the firewall and back down, so Suricata receives it twice, once per VLAN. Suricata tracks connections per VLAN, so detection still works correctly, but it can occasionally produce duplicate alerts.
