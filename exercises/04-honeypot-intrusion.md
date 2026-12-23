# 4. Honeypot intrusion

Simulating an intruder who has already got onto a PC in the trusted zone and starts looking around.

## Attack

```bash
ssh root@<decoy>     # got the password wrong once on purpose then logged in (fake password ofc)
whoami
cat /etc/passwd
uname -a
exit
```

I repeated it from Kali, first with the honeypot blocked as normal, then with the exercise rule turned on.

## What Wazuh saw

| Rule | Alert | Level | ATT&CK |
|---|---|---|---|
| 100136 | Firewall: \<intruder> reached the honeypot on port 22 | 10 | |
| 100131 | Honeypot: connection from \<intruder> | 10 | T1046 |
| 100132 | Honeypot: failed login | 10 | T1110 |
| 100133 | Honeypot: intruder logged in as root from \<intruder> | 12 | T1021.004 |
| 100134 | Honeypot: \<intruder> ran command: whoami (one alert per command) | 12 | T1059.004 |

From Kali with the honeypot blocked, `nmap -Pn -p 22,23 <decoy>` showed both ports filtered and raised no honeypot alerts. With the exercise rule on, the same alerts came through from Kali's address.

## Finding

Every step raised an alert, including each command typed. No legitimate device connects to the honeypot, so an alert from it means someone is moving around the network. The firewall rule still alerts if the Pi itself is down. Normal Kali exercises never reach it, so an alert from Kali without the exercise rule on would mean a firewall rule is broken.
