# Lab 2: Internal networks, static IPs and routing between two networks

## The task
**Lab 2:** Put two VMs on the same isolated internal network, give them static addresses and verify with `ping`:
- VM 1: `192.168.1.10/24`
- VM 2: `192.168.1.20/24`

**Lab 2+ (the "if you're bored" extension):** Three VMs and two networks, with VM 2 in the middle:

```
 VM 1                      VM 2                       VM 3
192.168.1.10 ── int1 ── 192.168.1.20 | 192.168.2.20 ── int2 ── 192.168.2.30
```

## Setup
- **VM 1:** my Ubuntu VM from [Lab 1](lab-1-network-commands.md) (`jenna-ubuntu`)
- **VM 2:** a new **Debian 13** VM (`jenna-debian`), my first Debian install, with two network adapters
- **VM 3:** another Ubuntu VM (`jenna-VMUb2`)

### Installing Debian
I used the **netinst** ISO: small to download, and the rest of the packages come from the internet during the install. Things that differ from Ubuntu's installer:
- **Root password left empty.** That disables the root account and gives my own user `sudo`. If you set a root password, your user does *not* get sudo automatically.
- The partitioning screen asks "Write the changes to disks?". The disk is the VM's virtual disk (a file on my host), so answering Yes is safe.
- I added **SSH server** in the software selection, so the VMs can log in to each other later.

### "Internal Network" in VMware
The lab instructions are written for VirtualBox's **Internal Network**. In VMware the same thing is called a **LAN Segment**: VM Settings → Network Adapter → LAN segment → LAN Segments… → Add. I created `int1` and `int2`. A LAN segment works like a switch only the VMs are connected to: no DHCP server and no internet, which is why every address has to be set by hand.

## Lab 2: two VMs, one network

Adding an address:
```
sudo ip address add 192.168.1.10/24 dev ens33
```

### Troubleshooting along the way

| Symptom | Cause | Fix |
|---|---|---|
| `ens33: <NO-CARRIER ...> state DOWN`, only an `fe80::` address | The virtual cable wasn't connected | Tick **Connected** and **Connect at power on** in the VM's network settings. `fe80::` is a link-local address the card gives itself; it doesn't mean there is a connection |
| Two `inet` lines: `192.168.113.137/24 ... dynamic` and my `192.168.1.20/24` | The adapter was still on **NAT** and had a DHCP lease, plus the address I added | An interface can hold several addresses. `dynamic` and `valid_lft 1703sec` gave away the DHCP lease. Switching to the LAN segment removed it |
| `ping: connect: Network is unreachable` after switching to the LAN segment | My manually added address disappeared when the link went down and up | Re-add the address. Without an address there is no route for `192.168.1.0/24`, so the kernel gives up before the packet leaves the machine |
| `RTNETLINK answers: Operation not permitted` | Forgot `sudo` | Changing network settings needs root |
| `!! sudo` → `Error: either "local" is duplicate, or "sudo" is garbage.` | `!!` expands to the previous command, so `sudo` ended up as an argument to `ip` | It's `sudo !!`, with `sudo` first |

## Lab 2+: routing between two networks

Pinging `192.168.2.20` from VM 1 gave **Network is unreachable**, even though it's an address on VM 2. VM 1's routing table only knew `192.168.1.0/24` and had no default route, so it had nowhere to send the packet. Two things were missing:

**1. VM 2 has to forward packets.** Linux doesn't route between its interfaces by default:
```
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl --system
```

**2. VM 1 and VM 3 need a route to the other network**, via VM 2's address on *their own* network:
```
# VM 1
sudo ip route add 192.168.2.0/24 via 192.168.1.20
# VM 3
sudo ip route add 192.168.1.0/24 via 192.168.2.20
```
The route is needed in both directions: otherwise the ping arrives but the reply can't find its way back.

### Making it permanent with `nmcli`
Addresses added with `ip` kept disappearing. NetworkManager tried DHCP on the LAN segment, failed, and cleaned up the interface. `nmcli con show` on VM 3 showed two profiles (`netplan-ens33` and `Wired connection 1`), both with `--` under DEVICE, meaning neither was active.

The fix was a new static profile locked to each interface, with a higher autoconnect priority so it wins over the old profiles:

```
# VM 1
sudo nmcli con add type ethernet ifname ens33 con-name int1 \
  ipv4.method manual ipv4.addresses 192.168.1.10/24 \
  ipv4.routes "192.168.2.0/24 192.168.1.20" connection.autoconnect-priority 10
sudo nmcli con up int1

# VM 2 (two interfaces, no routes needed, it's directly on both networks)
sudo nmcli con add type ethernet ifname ens33 con-name int1 \
  ipv4.method manual ipv4.addresses 192.168.1.20/24 connection.autoconnect-priority 10
sudo nmcli con add type ethernet ifname ens37 con-name int2 \
  ipv4.method manual ipv4.addresses 192.168.2.20/24 connection.autoconnect-priority 10
sudo nmcli con up int1 && sudo nmcli con up int2

# VM 3
sudo nmcli con add type ethernet ifname ens37 con-name int2 \
  ipv4.method manual ipv4.addresses 192.168.2.30/24 \
  ipv4.routes "192.168.1.0/24 192.168.2.20" connection.autoconnect-priority 10
sudo nmcli con up int2
```

### Which adapter is which?
With two adapters on VM 2, I matched the **MAC addresses**: `ip -br link` in Linux against VM Settings → Network Adapter → Advanced… in VMware. Another way is to untick **Connected** on one adapter and see which interface goes `DOWN`.

### More things that tripped me up
- **I checked the wrong VM.** `jenna-VMUb2` sounds like VM 2, but it was VM 3 (`192.168.2.30`). VM 3 showing `ip_forward = 0` was correct, since only the router needs forwarding. Lesson: name VMs after their role (`sudo hostnamectl set-hostname vm3`).
- **`sysctl: command not found` on Debian.** Admin tools live in `/usr/sbin`, which is only in root's `PATH` on Debian. `sudo sysctl net.ipv4.ip_forward` works, and so does `cat /proc/sys/net/ipv4/ip_forward`.
- **"Network is unreachable" is a local error.** It's raised on the machine sending the ping, before anything leaves it. A problem on the other end gives a timeout or "Destination Host Unreachable" instead. Knowing that told me to look at the *sender's* addresses and routes.

## Result
VM 1 can reach VM 3 through VM 2. `tracepath` from VM 1:

```
 1?: [LOCALHOST]                      pmtu 1500
 1:  ???                                       1.311ms
 1:  ???                                       0.761ms
 2:  ???                                       1.325ms reached
     Resume: pmtu 1500 hops 2 back 2
```

Two hops: first VM 2 (the router), then VM 3 (`reached`). The `???` is tracepath failing to look up names, since there is no DNS on the LAN segments. `tracepath -n` shows the plain addresses.

## Side notes
- **Installing `open-vm-tools-desktop`** needs internet, so the adapter has to go back to NAT temporarily. `apt` hung on `security.ubuntu.com` ("Waiting for headers") while the mirror at `se.archive.ubuntu.com` worked fine. A common cause is the server answering over IPv6, which the VM can't reach through VMware's NAT. `sudo apt -o Acquire::ForceIPv4=true update` forces IPv4.
- **Copy and paste into the VM** still doesn't work for me. Things to check: VM Settings → Options → Guest Isolation, a reboot after installing the tools, and `Ctrl+Shift+V` (not `Ctrl+V`) in the terminal.

## What I learned
- **An IP address and a physical connection are two different things.** Two VMs can have addresses in the same subnet and still not reach each other if they're on different virtual networks (NAT vs LAN segment). Layer 3 needs layer 2 underneath.
- **The routing table decides everything.** Without an address on an interface there is no route to that network, and without a route the kernel won't even try.
- **A router is just a machine with a leg in each network and forwarding turned on.** VM 2 needed nothing more than two addresses and `ip_forward=1`.
- **Routes go both ways.** The reply needs a way back just as much as the request needs a way there.
- **`ip` changes are temporary.** For anything that should survive a reboot or a link flap, configure the service that manages the network (here NetworkManager via `nmcli`).
- **Debian and Ubuntu are close, but not identical:** root vs sudo in the installer, `/usr/sbin` not in a normal user's `PATH`.
