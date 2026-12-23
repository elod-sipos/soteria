# 3. Network IDS

Suricata listening on the switch's mirror port, with its alerts sent to Wazuh and re-scored by severity (100120 to 100122).

## Attack

```bash
nmap -T4 <target>                     # fast scan
echo id | nc <target> <shell-port>    # msf2 has an open root shell, this just asks it which user it is
```

To the firewall, the second command is an ordinary allowed connection. The response is a root shell answering.

## What each layer saw

| Activity | Suricata | Wazuh |
|---|---|---|
| Fast scan | 5 ET SCAN alerts for probes to database and VNC ports | 100122, level 6 |
| Root shell responding | ATTACK_RESPONSE "id check returned root" | 100120, level 12, T1059 |
| Kali joining the network | ET INFO "Possible Kali Linux hostname in DHCP Request" | 100121, level 10 |

## Finding

The firewall logs only show an allowed connection here. Suricata reads the traffic itself, so it saw root's user ID coming back and flagged that the attack had worked. It also identified Kali from the hostname it sends when joining the network.

Without the custom rules, Wazuh would have put the root shell at level 3, the same as every other Suricata alert. I also suppressed the Kali hostname alert for my own Kali only, so any other Kali on the network is still flagged.
