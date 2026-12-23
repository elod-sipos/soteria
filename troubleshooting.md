# Troubleshooting

Problems I ran into while building the lab and how I fixed them.

### Block rule set to Pass

When I first booted Kali in the attacker zone, it could ping my admin laptop. The last rule in the zone was named `ATTACKER_BLOCK_ALL`, but its action was still Pass because I had cloned it from the pass rule above and never changed it. The zone had been open since I created it, and nothing caught it because there were no devices in it yet. I changed the action to Block and now test every new zone from the inside straight away, with one connection that should work and one that shouldn't.

### Threat intel rules not loading

The Wazuh manager log warned at every restart that three lists couldn't be loaded and that rules 99901 to 99920 would be ignored. These are Wazuh's built-in IoC rules. The lists ship with Wazuh, but the installer doesn't register them in `ossec.conf`. After adding them and restarting, the lists compiled and the warnings stopped.

### Port scan rules never firing

`wazuh-logtest` showed each event matching my building block rule, but the scan rules never triggered. The building block was set to level 0, and Wazuh discards level 0 matches before frequency rules can count them. Raising it to level 1 fixed it, and all three scan rules fired on the next test.

### Firewall blocks not alerting

Blocks were reaching Wazuh but never showing up as alerts. I checked each step in turn: packets arriving (tcpdump), no socket drops (`/proc/net/udp`), the listener working (debug logging), events being archived (`logall_json`), and finally which rule they matched. Wazuh's built-in rule for single blocks only counts them and alerts at 18 blocks in 45 seconds, so this was by design. I added rule 100100 to alert on single blocks.

### Locked out of all admin interfaces

While reordering firewall rules, one landed above all of my admin rules and I applied it. I lost access to the firewall, Proxmox, the switch and Wazuh at the same time. I got back in through a switch port on the management network using OPNsense's anti-lockout rule, fixed the order, and kept that port as a permanent recovery door.

### DNS failing when G3 was off

All DNS went through Pi-hole, which runs on G3, so name resolution failed whenever G3 was down. I set up Unbound on the firewall with the same blocklists as a second DNS server and tested the failover by stopping Pi-hole.

### Overlapping subnets

I saw odd routing and the switch appearing on my home network. The lab's management network was using the same range as my ISP router, so I moved it to a different range.

### DHCP not working on a new interface

After moving the target zone to its own firewall port, G1 worked but the first VM on it never received an address. G1 only worked because it uses a static IP. The DHCP service was still bound to the old interface, and restarting it fixed the problem.

### Dashboard broken after an upgrade

The Wazuh dashboard showed "Application Not Found" after an `apt full-upgrade` jumped Wazuh several versions. The saved config pointed to an app path that no longer existed. I corrected the path and now hold the Wazuh packages so they only upgrade when I choose.

### NAS failure

The NAS stopped booting, with no video and red status LEDs. It behaved the same with the original RAM and no drives installed, which matches a known hardware fault in that generation, and the CPU is soldered to the board. I moved logs and backups to temporary storage until it's replaced.

### Empty Proxmox backup

My Proxmox config backup listed the VM config folders but they were empty. On Proxmox those folders are symlinks, and `tar` stores the link rather than its contents. Running it again with `tar -h` fixed it. I now list the contents of every backup before relying on it.

### VMs not starting on G1

Proxmox installed without issues, but no VM would start. HP ships VT-x disabled, and on this BIOS version the setting was under Security instead of Advanced. After enabling it, `grep -c vmx /proc/cpuinfo` confirmed it was on.
