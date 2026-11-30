# Lab 1: Finding my way around the network from the command line

## The task
Set up a Linux VM and figure out the commands for five things:

1. Looking up my IP address on the network
2. Showing the routing table
3. Showing the ARP cache (the IP-to-MAC table)
4. Showing the TCP ports that are currently listening
5. Showing all active connections

## Setup
- **Hypervisor:** VMware Workstation on my Windows host. The teacher recommended VirtualBox but allowed any hypervisor, and I already had VMware installed. The lab itself only uses commands inside Linux, so the choice doesn't matter here.
- **Guest:** Ubuntu, with the network adapter on **NAT** so the VM gets an address via DHCP and can reach the internet.
- **Installer choices:** I left "third-party software for graphics and Wi-Fi" and "additional media formats" unchecked. In a VM, Linux only sees VMware's virtual hardware, so real NVIDIA or Wi-Fi drivers do nothing, and Ubuntu installs `open-vm-tools` on its own when it detects VMware.

My first attempts ran in Ubuntu's **live mode** straight from the ISO (the prompt said `ubuntu@ubuntu`). It works for a quick lab, but nothing survives a reboot, so I installed Ubuntu properly before continuing.

## Answers

| Goal | Command | Short form |
|---|---|---|
| My IP address | `ip address` | `ip a` (or `ip -br a` for one line per interface) |
| Routing table | `ip route` | `ip r` |
| ARP cache | `ip neighbor` | `ip n` |
| Listening TCP ports | `ss -tln` | |
| All active TCP connections | `ss -tan` | |

The `ss` flags: `-t` = TCP only, `-l` = listening only, `-a` = all (listening and established), `-n` = numeric (port `22` instead of `ssh`). Flags can be combined, so `ss -t -l -n` is the same as `ss -tln`.

## Reading the output

### `ip a`
Under my network card `ens33`, the line starting with `inet` holds the IPv4 address (`192.168.113.137/24`). The `lo` interface with `127.0.0.1` is loopback, the machine talking to itself, not my address on the network. `inet6` lines are IPv6.

### `ip route`
```
default via 192.168.113.2 dev ens33 proto dhcp src 192.168.113.137 metric 100
192.168.113.0/24 dev ens33 proto kernel scope link src 192.168.113.137 metric 100
```
- `default via 192.168.113.2`: everything that doesn't match another line goes to VMware's NAT gateway.
- `192.168.113.0/24 ... scope link`: addresses in my own subnet are reached directly, without a router.
- `src 192.168.113.137`: my own address.

### `ip neighbor`
```
192.168.113.2 dev ens33 lladdr 00:50:56:e5:61:46 STALE
192.168.113.254 dev ens33 lladdr 00:50:56:f3:db:0b STALE
```
- `.2` is the NAT gateway (the same address as in the routing table) and `.254` is VMware's DHCP server.
- `lladdr` is the MAC address. The prefix `00:50:56` belongs to VMware, so these are virtual devices.
- `STALE` means the entry exists but hasn't been confirmed recently. The kernel checks it again the next time traffic goes there, and after a `ping` it turns into `REACHABLE`.

## My mistakes, and what they taught me

| What I typed | What happened | Why |
|---|---|---|
| `ip -a` | Just printed the help text | The syntax is `ip [OPTIONS] OBJECT {COMMAND}`. `-a` is an option, and I gave no **object** (what I want to look at) |
| `ipa` | `Command 'ipa' not found` | Objects can be shortened to one letter, but there has to be a **space** after `ip` |
| `netstat man` | `Command 'netstat' not found` | Wrong order (it's `man netstat`), and `netstat` belongs to the old `net-tools` package, which isn't installed by default anymore |
| `ip ntable` | Lots of settings, no addresses | `ntable` shows the *settings* of the neighbour table (timeouts, size limits), not its contents |
| `ss -l` | A long list of `nl` sockets | Without a type filter, `ss` shows every socket type. `nl` are netlink sockets, used between programs and the kernel, not network traffic |
| `ss -lBn` | Almost empty output | `-B` means "bound-inactive". The TCP flag is `-t` |

`RTNETLINK answers: Invalid argument` appeared above some `ss` output. It shows up when `ss` asks the kernel about a socket type the VM doesn't support, and it doesn't affect the result.

## Old tools vs new tools

| Task | Modern (`iproute2`, installed) | Legacy (`net-tools`, often missing) |
|---|---|---|
| IP addresses | `ip a` | `ifconfig` |
| Routing table | `ip route` | `route -n` |
| ARP cache | `ip neighbor` | `arp -n` |
| Sockets and ports | `ss` | `netstat` |

The old commands still show up in guides and on older systems, so they're worth recognising.

## What I learned
- **Read the usage line.** `ip [OPTIONS] OBJECT {COMMAND}` told me exactly what was wrong with `ip -a`. One tool (`ip`) with different objects covers addresses, routes and neighbours.
- **`man <command>`** is the fastest way to find the right flag, as long as I put the words in the right order.
- **Filter early.** `ss` without flags shows everything; `-t`, `-l` and `-n` turn it into something readable.
- **The same addresses show up everywhere.** The gateway `192.168.113.2` appeared both in the routing table and in the ARP cache, which made it clear how layer 3 (where to send) and layer 2 (which MAC to send to) fit together.
- **MAC prefixes reveal the vendor.** `00:50:56` = VMware.
