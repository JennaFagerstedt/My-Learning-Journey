# Networking

A five-week networking course: networking basics, switching and routing, protocols, and firewalls and security, ending with a lab week. Examined with a multiple choice test and a graded lab.

I run the labs in **VMware Workstation** on my Windows host, with Ubuntu and Debian VMs. The course material is written for VirtualBox, so part of the work is translating it to VMware (for example, VirtualBox's *Internal Network* is a *LAN Segment* in VMware).

## Contents

| Page | What it covers |
|---|---|
| [lab-1-network-commands.md](lab-1-network-commands.md) | Lab 1: finding my IP address, routing table, ARP cache, listening ports and active connections with `ip` and `ss`. Reading the output, my mistakes, old vs new tools |
| [lab-2-internal-networks-and-routing.md](lab-2-internal-networks-and-routing.md) | Lab 2 and 2+: VMware LAN segments, static IPs, turning a Debian VM into a router between two networks, static routes, permanent config with `nmcli`, troubleshooting "Network is unreachable" |

## Status
| Exercise | Status |
|---|---|
| Lab 1: network commands | Done |
| Lab 2: two VMs on an internal network | Done |
| Lab 2+: three VMs, two networks, routing | Done, verified with `tracepath` |

## Related work
- [Operating Systems: Windows and Linux](../operating-systems-windows-linux/): DNS with `nslookup` and my earlier VMware NAT troubleshooting.
- [Nordkap Konsult AB](../../projects/nordkap-it-environment/): Ubuntu Server with netplan and ufw.
