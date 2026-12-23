# Exercises

Attacks run from Kali against the lab, and what detected them. The target is rolled back to a clean snapshot after each one.

| # | Exercise | Result |
|---|---|---|
| 1 | [Baseline scan](01-baseline-scan.md) | Fully logged by the firewall, but no alert identified it as a scan |
| 2 | [Scan rules on firewall logs](02-correlation-rules.md) | Port scan, sweep and blocked scan each raise one MITRE-mapped alert |
| 3 | [Network IDS](03-network-ids.md) | Suricata detects scanner probes, Kali itself and a root shell responding |
| 4 | [Honeypot intrusion](04-honeypot-intrusion.md) | Each step of an intrusion appears in Wazuh, including every command |
