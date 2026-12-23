# 2. Proxmox hosts

| Host | Hardware | Runs |
|---|---|---|
| G3 | EliteDesk 800 G3 DM, i5-6500T, 16 GB | Wazuh, Suricata, Pi-hole |
| G1 | EliteDesk 800 G1 DM, i5-4570T, 8 GB | Metasploitable 2 |

## Setup

- Static IP outside the DHCP pool
- Disabled the enterprise repositories, which need a subscription, and switched to no-subscription before updating. I check `pveversion` afterwards, because one update finished without actually upgrading Proxmox
- DNS and time pointed at the firewall, since the firewall rules block any other resolver
- VT-x enabled in the BIOS. HP ships it disabled, and on the G1 the option was under Security rather than Advanced. `grep -c vmx /proc/cpuinfo` confirms it's on

## G3 networking

G3 has two bridges. vmbr0 is the main bridge for management and VMs. vmbr1 sits on the USB adapter connected to the switch's mirror port, has no IP address, and only the Suricata VM is attached to it. Full file: [configs/proxmox-g3/interfaces](../configs/proxmox-g3/interfaces).

```
# usb nic plugged into the mirror port on the switch
iface enx-usb-nic inet manual
	post-up ip link set dev enx-usb-nic promisc on
	post-up ethtool -K enx-usb-nic gro off lro off || true

# vmbr1 = sensor bridge, only the suricata vm is on it. no ip
auto vmbr1
iface vmbr1 inet manual
	bridge-ports enx-usb-nic
	bridge-stp off
	bridge-fd 0
	bridge-ageing 0
```

## Start order

Pi-hole starts first since everything uses it for DNS, followed by Wazuh and then Suricata.
