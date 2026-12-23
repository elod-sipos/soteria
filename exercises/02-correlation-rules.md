# 2. Scan rules on firewall logs

The same attacks after adding custom Wazuh rules for scans and sweeps (100110 to 100113, see [detections](../detections/README.md)).

## Attack

```bash
nmap -T4 <target>              # fast scan on a target
nmap -sn <target-range>/24     # sweep the whole target range
nmap -T4 <admin-laptop>        # scan the laptop (kali isnt allowed there so it all gets blocked)
```

I also ran a normal package update to check it didn't trigger anything.

## What Wazuh saw

| Attack | Alert | Level |
|---|---|---|
| Port scan | 100111 Port scan: \<attacker> probed 20+ ports on \<target> within 10 seconds | 10 |
| Sweep | 100112 Network sweep: \<attacker> contacted 10+ hosts within 30 seconds | 10 |
| Blocked scan | 100113 Blocked port scan: \<attacker> hit 20+ blocked ports within 10 seconds | 10 |
| Package update | No alert | |

## Finding

Each attack raised exactly one alert naming the source, target and MITRE technique. On the first run nothing fired, because the building block rule was set to level 0 and Wazuh doesn't count level 0 matches. Changing it to level 1 fixed it.
