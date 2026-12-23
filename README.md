# Soteria

**A segmented home lab for attacking a network and detecting it.**

[Hardware](#hardware) • [Network](#network) • [Built with](#built-with) • [Docs](#documentation)

> *Soteria*: the Greek goddess of safety and protection.

---

## Overview

**Project status: v1.0 · work in progress**

Soteria is a home security lab built to practise attacking a network and detecting it. The network is split into separate zones behind a default-deny firewall, and a Wazuh SIEM collects the firewall logs, alerts from a network IDS on a mirrored switch port, and logs from agents on the machines. Attacks run from an isolated Kali zone against vulnerable targets, and the detection rules are tuned based on what gets picked up and what gets missed.

### Features

- Six zones (five VLANs and a dedicated port) with default-deny between them and every block logged
- A single admin laptop as the only device with management access
- A recovery port on the switch that firewall rules can't lock out
- Ad-blocking DNS with DNSSEC and a backup resolver
- Wazuh SIEM with custom rules for port scans and network sweeps, mapped to MITRE ATT&CK
- Suricata IDS (~54,000 ET Open rules) on a mirror port, with its alerts re-scored by severity in Wazuh
- Honeypot that records every login and command, with a backup alert on the firewall in case it goes down
- Wazuh's built-in threat intel IoC matching
- Isolated Kali zone and a vulnerable target (Metasploitable 2)
- All clocks synced to the firewall so log timestamps line up
- Verified configuration backups

---

## Hardware

| | Firewall | SIEM host | Target host | Honeypot | Switch |
|---|---|---|---|---|---|
| **Model** | Fujitsu Futro S930 | HP EliteDesk 800 G3 DM 35W | HP EliteDesk 800 G1 DM | Raspberry Pi 3 Model A+ | TP-Link TL-SG108E |
| **CPU** | AMD GX-424CC, 4 cores | Intel Core i5-6500T, 4 cores | Intel Core i5-4570T, 2 cores / 4 threads | Broadcom BCM2837B0, 4 × Cortex-A53 | |
| **RAM** | 16 GB | 16 GB DDR4 | 8 GB DDR3 | 512 MB | |
| **Storage** | 32 GB SSD | 120 GB SATA SSD | 120 GB SATA SSD | 64 GB microSD (A2) | |
| **Network** | Intel I340-T4, 4 × gigabit | Onboard gigabit + USB gigabit (IDS sensor) | Onboard gigabit | USB Ethernet adapter | 8 × gigabit, VLANs, port mirroring |
| **OS** | OPNsense | Proxmox VE 9 | Proxmox VE 9 | Raspberry Pi OS Lite (64-bit) | Stock firmware |
| **Runs** | Routing, firewall, DHCP, DNS, NTP | Wazuh, Suricata, Pi-hole | Vulnerable targets | Cowrie honeypot | Zone separation, traffic mirror |

**Laptop:** ASUS Vivobook S 14 (AMD Ryzen 9 270, 32 GB) running Arch Linux. It is the only admin device in the lab and also hosts the Kali VM (VirtualBox) on its own tagged VLAN.

### What runs where

| Host | Guest | Type | Resources | Purpose |
|---|---|---|---|---|
| SIEM host | Wazuh | VM | 4 vCPU, 8 GB | SIEM: manager, indexer, dashboard |
| SIEM host | Suricata | VM | 2 vCPU, 3 GB | Network IDS on the mirror interface |
| SIEM host | Pi-hole | LXC | 1 vCPU, 512 MB | Primary DNS and ad blocking |
| Target host | Metasploitable 2 | VM | | Vulnerable target, rolled back to a clean snapshot after every exercise |
| Laptop | Kali Linux | VM | 6 GB | Attacker |

---

## Network

[![Soteria network diagram](assets/network.svg)](assets/network-large.png?raw=true)

*Click the diagram to open it full size.*

| Zone | Purpose | What it may reach |
|---|---|---|
| **TRUSTED** | Admin laptop and personal PC | Admin access to every zone (admin laptop only) |
| **SIEM** | Monitoring stack | Firewall DNS and NTP, the web for updates, storage |
| **ISOLATED** | Honeypot and untrusted devices | The SIEM's agent port and NTP only; no internet |
| **ATTACKER** | Kali | The target range and the internet; every other private network blocked |
| **ATTACK** | Vulnerable targets | Only the honeypot's decoy ports; on a dedicated firewall port, off the switch |
| **STORAGE** | NAS | Only the honeypot's decoy ports |

Every zone ends with a logged block rule, so anything not explicitly allowed is stopped and recorded. More detail in [architecture/](architecture/).

---

## Built with

| Tool | Role |
|---|---|
| [OPNsense](https://opnsense.org/) | Firewall, routing, Kea DHCP, Unbound DNS (DNSSEC), NTP |
| [Proxmox VE](https://www.proxmox.com/) | Virtualisation on both mini PCs |
| [Wazuh](https://wazuh.com/) | SIEM: log collection, correlation, alerting, dashboards |
| [Suricata](https://suricata.io/) | Network intrusion detection on the mirrored traffic |
| [ET Open](https://rules.emergingthreats.net/) | Suricata ruleset |
| [Cowrie](https://github.com/cowrie/cowrie) | SSH and Telnet honeypot |
| [Pi-hole](https://pi-hole.net/) | DNS filtering |
| [Kali Linux](https://www.kali.org/) | Attacker toolkit |
| [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) | Vulnerable target |
| [MITRE ATT&CK](https://attack.mitre.org/) | Technique mapping for the detections |

---

## Documentation

| Folder | Contents |
|---|---|
| [architecture/](architecture/) | Network layout and design decisions |
| [build/](build/) | How each component was built |
| [configs/](configs/) | Config files from each machine |
| [detections/](detections/) | Custom Wazuh rules and Suricata tuning |
| [exercises/](exercises/) | Attack simulations and what detected them |
| [troubleshooting.md](troubleshooting.md) | Problems hit during the build and how they were fixed |

---

## Acknowledgements

- [Wazuh documentation](https://documentation.wazuh.com/) and its default ruleset
- [Suricata documentation](https://docs.suricata.io/) and the [Emerging Threats](https://rules.emergingthreats.net/) open ruleset
- [Cowrie](https://github.com/cowrie/cowrie) by Michel Oosterhof and contributors
- [MITRE ATT&CK](https://attack.mitre.org/)
