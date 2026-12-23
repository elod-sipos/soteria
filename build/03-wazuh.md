# 3. Wazuh

Wazuh 4.14 all-in-one (manager, indexer and dashboard) on an Ubuntu Server VM with 4 vCPU and 8 GB RAM.

## Setup

- Ubuntu's installer only allocated half the disk to the root volume, which I fixed with `growpart`, `pvresize` and `lvextend -r`
- DNS and time pointed at the firewall
- Installed with the official installation script
- Wazuh packages are held with `apt-mark hold`, after an `apt full-upgrade` once jumped several versions and broke the dashboard

## Log sources

| Source | Method |
|---|---|
| OPNsense | Syslog |
| Suricata | Wazuh agent reading `eve.json`, alerts only |
| Cowrie | Wazuh agent reading `cowrie.json` |
| G3 | Wazuh agent |

The Suricata agent only forwards alerts. Forwarding every flow and DNS event would add a lot of load for no detection benefit.

## Rules

Custom rules are in `/var/ossec/etc/rules/local_rules.xml` and listed in [detections](../detections/). My process for changing them:

```bash
sudo cp local_rules.xml local_rules.xml.bak-<date>    # backup first always
sudo nano local_rules.xml                             # make the change
sudo /var/ossec/bin/wazuh-analysisd -t                # check i didnt break the syntax
sudo /var/ossec/bin/wazuh-logtest                     # paste in a real log line, see if my rule catches it
sudo systemctl restart wazuh-manager                  # restart so its live
# then run the attack again and check the dashboard
```

## Threat intel lists

Wazuh includes 20 IoC rules (99901 to 99920) that match events against lists of known malicious IPs, domains and file hashes. The lists ship with Wazuh, but the installer doesn't register them in `ossec.conf`, so all 20 rules are skipped. Adding them fixed it:

```xml
<list>etc/lists/malicious-ioc/malicious-ip</list>
<list>etc/lists/malicious-ioc/malicious-domains</list>
<list>etc/lists/malicious-ioc/malware-hashes</list>
```

## Retention

Alerts stay searchable in the dashboard, and a nightly cron job removes raw archives older than 30 days.
