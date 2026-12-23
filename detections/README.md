# Detections

Custom Wazuh rules and what each one detects. The full rule file is [wazuh/local_rules.xml](wazuh/local_rules.xml), and Suricata tuning is in [suricata/](suricata/).

## Coverage

| Rule | ATT&CK | Detects | Source | Level |
|---|---|---|---|---|
| 100111 | T1046 | 20+ ports on one host in 10 seconds | Firewall | 10 |
| 100113 | T1046 | 20+ blocked ports in 10 seconds | Firewall | 10 |
| 100112 | T1018 | 10+ hosts contacted in 30 seconds | Firewall | 10 |
| 100122 | T1046 | Suricata severity 2, mostly ET SCAN probes | Suricata | 6 |
| 100120 | T1059 | Any ATTACK_RESPONSE signature, e.g. a shell responding | Suricata | 12 |
| 100121 | | Any Suricata severity 1 | Suricata | 10 |
| 100131 | T1046 | Connection to the honeypot | Cowrie | 10 |
| 100132 | T1110 | Failed login on the honeypot | Cowrie | 10 |
| 100133 | T1021.004 | Successful login on the honeypot | Cowrie | 12 |
| 100134 | T1059.004 | Every command typed on the honeypot | Cowrie | 12 |
| 100136 | | Any allowed connection to the honeypot, works even if the Pi is down | Firewall | 10 |

Supporting rules used by the ones above:

| Rule | Level | Purpose |
|---|---|---|
| 100100 | 5 | Alerts on single firewall blocks, also feeds 100113 |
| 100101 | 0 | Ignores broadcast blocks on the trusted network |
| 100102 | 0 | Ignores msf2's NetBIOS broadcasts |
| 100110 | 1 | Every allowed connection from the attacker zone, counted by 100111 and 100112 |
| 100130 | 3 | Every Cowrie event, parent of the honeypot rules |

## Scan rules

A single allowed connection isn't suspicious, but 20 connections from one source to 20 different ports on the same host within 10 seconds is a port scan. Wazuh frequency rules count matches of a building block rule and fire when the count passes a threshold:

```xml
<rule id="100111" level="10" frequency="20" timeframe="10" ignore="120">
  <if_matched_sid>100110</if_matched_sid>
  <same_srcip />
  <same_dstip />
  <different_dstport />
  <description>Port scan: $(srcip) probed 20+ ports on $(dstip) within 10 seconds</description>
  <mitre><id>T1046</id></mitre>
</rule>
```

`ignore="120"` stops one scan from producing dozens of alerts. The building block needs to be at least level 1, because Wazuh discards level 0 matches before frequency rules can count them.

## Suricata severity

By default Wazuh gives every Suricata alert level 3, including a root shell. These rules use Suricata's own severity instead:

| Suricata | Wazuh level |
|---|---|
| ATTACK_RESPONSE | 12 |
| Severity 1 | 10 |
| Severity 2 | 6 |
| Anything else | 3 |

## Honeypot

Cowrie writes one JSON line per event. Rule 100130 matches all of them, and the rules below it pick out connections, logins and commands, including the attacker's address and input in the alert:

```
Honeypot: intruder logged in as root from <address>
Honeypot: <address> ran command: cat /etc/passwd
```
