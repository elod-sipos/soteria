# 4. Suricata

Suricata 8 on a dedicated Ubuntu Server VM on G3, with 2 vCPU, 3 GB RAM and a 16 GB disk.

## Interfaces

| Interface | Bridge | IP | Use |
|---|---|---|---|
| ens18 | vmbr0 | Yes | Management, updates, Wazuh agent |
| ens19 | vmbr1 (mirror) | No | Capture only |

ens19 has no IP address, so nothing on the network can reach it. Full file: [configs/suricata/60-sensor.yaml](../configs/suricata/60-sensor.yaml).

```yaml
    ens19:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []
      generic-receive-offload: false
      large-receive-offload: false
```

Before installing anything, I confirmed mirrored traffic was arriving with `sudo tcpdump -i ens19 -c 20 -nn`.

## Configuration

Changes to `suricata.yaml`:

```yaml
vars:
  address-groups:
    EXTERNAL_NET: "any"          # kali is inside my network so the default wouldnt catch half of it

af-packet:
  - interface: ens19

outputs:
  - eve-log:
      community-id: true         # gives each connection an id so i can match it up in other tools
```

## Rules

```bash
sudo suricata-update                                # pulls the ET Open rules
sudo suricata -T -c /etc/suricata/suricata.yaml     # test the config first so i dont break it
sudo systemctl restart suricata
```

About 54,000 rules are enabled. Tuning is covered in [detections/suricata](../detections/suricata/).

## Wazuh integration

A Wazuh agent on the VM forwards alerts from `eve.json`. Custom rules then re-score them by severity (see [detections](../detections/)).

To test the full chain, I connect to Metasploitable's open root shell. It returns root's user ID in plain text, Suricata detects it, and it appears in Wazuh at level 12.
