# Configs

The real config files from the lab, with addresses, the decoy's name and the admin SSH port swapped out.

| Folder | Machine | Files |
|---|---|---|
| [honeypot/](honeypot/) | Raspberry Pi | Cowrie, nftables redirect, systemd units, SSH, Wazuh agent |
| [suricata/](suricata/) | Suricata VM | Sensor interface (netplan), Wazuh agent |
| [proxmox-g3/](proxmox-g3/) | SIEM host | Network bridges, including the sensor bridge |

Wazuh rules and Suricata tuning are in [detections/](../detections/).
