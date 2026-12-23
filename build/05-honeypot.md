# 5. Honeypot

Cowrie running on a Raspberry Pi 3 Model A+ as a decoy. The config files are in [configs/honeypot](../configs/honeypot/).

## Pi setup

The 3 A+ has no Ethernet port, so it uses a USB Ethernet adapter. It runs Raspberry Pi OS Lite 64-bit with SSH enabled. In `/boot/firmware/config.txt` I disabled Wi-Fi and Bluetooth and reduced GPU memory, which freed up about 50 MB of RAM on a 512 MB board:

```ini
dtoverlay=disable-wifi
dtoverlay=disable-bt
gpu_mem=16
```

## Moving the real SSH

The Pi's real SSH runs on a non-standard port with key-only login, leaving port 22 for Cowrie ([10-honeypot.conf](../configs/honeypot/10-honeypot.conf)). I checked the settings with `sudo sshd -T` and confirmed a password login was refused before closing my existing session. Only the admin laptop can reach that port.

## Cowrie

Cowrie is installed from source under its own user (no password, no sudo) in a Python virtual environment. It listens on 2222 and 2223 so it never needs root, and nftables redirects ports 22 and 23 to it:

```
    # ssh 22 -> cowrie
    tcp dport 22 redirect to :2222
    # telnet 23 -> cowrie
    tcp dport 23 redirect to :2223
```

A systemd service starts it at boot and restarts it on failure, and a daily timer removes logs and session recordings older than 30 days.

Cowrie stores every password in plain text, so I only test it with fake credentials.

## Wazuh integration

A Wazuh agent reads `cowrie.json`. Each event is a single JSON line, so Wazuh's built-in JSON decoder handles it, and rules 100130 to 100136 turn the events into alerts.

## Lockdown

Once set up, the Pi can only reach the Wazuh agent ports and NTP on the firewall, with no internet access. I verified this with `ping 1.1.1.1` (fails), `timedatectl` (synced) and the agent status (connected).

## Testing

| Test | Result |
|---|---|
| From TRUSTED: SSH in, fail once, log in, run commands | Every step alerted in Wazuh |
| From Kali with the honeypot blocked | Ports filtered, no honeypot alerts |
| From Kali with the exercise rule enabled | Same alerts, from Kali's address |
