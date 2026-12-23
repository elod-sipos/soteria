# Wazuh rules

[local_rules.xml](local_rules.xml) contains all of my custom rules (100100 and up). It lives in `/var/ossec/etc/rules/` on the Wazuh VM. The IPs in it aren't the real ones.

| Group | Rules | Purpose |
|---|---|---|
| opnsense | 100100 to 100102 | Single block alerts and noise filters |
| opnsense, recon | 100110 to 100113 | Port scans and sweeps |
| suricata | 100120 to 100122 | Re-scoring Suricata alerts |
| honeypot, cowrie | 100130 to 100136 | Honeypot tripwire |
