# 1. Baseline scan

A service scan against Metasploitable with only the firewall and default Wazuh rules in place.

## Attack

```bash
nmap -sV <target>
```

nmap found 23 open services in about three minutes, including a backdoored FTP server and an open root shell.

## What each layer saw

| Layer | Result |
|---|---|
| Firewall | Logged every probe as a pass. It also blocked the target's ident callbacks to Kali on port 113, which is what slowed the scan down |
| Wazuh | No alert identified the scan. One generic alert fired for a spike in log volume, along with a couple of single-block alerts |

## Finding

The firewall recorded the whole scan, but Wazuh only noticed an increase in log volume. One allowed connection looks normal, and Wazuh had no rule yet to count how many came from the same source.
