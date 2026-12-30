# Harbour Lens Studio – Small Office Network

A working network for a fictional photography studio in Sydney, built in **Cisco Packet Tracer**.
It splits the office into five VLANs, routes between them with a single router, hands out addresses
automatically with DHCP, resolves internal names with DNS, and keeps guest Wi-Fi away from staff
systems with an access control list.

![How a message travels through the network](docs/traffic-flow.gif)

## What this project shows

- VLSM subnetting of one /24 into five right-sized subnets, with 10% growth
- VLANs and 802.1Q trunks on Cisco 2960 switches
- Inter-VLAN routing with router-on-a-stick (sub-interfaces on a Cisco 2911)
- DHCP pools per VLAN, with gateways excluded
- An internal DNS server with an A record
- WPA2-secured guest Wi-Fi on its own VLAN
- An extended ACL that blocks guests from internal subnets but still allows DNS
- Testing and troubleshooting from the CLI

## Topology

![Topology](screenshots/topology.png)

- **R1** connects to **SW-A** over one trunk. R1 has one sub-interface per VLAN.
- **SW-A** (Building A) and **SW-B** (Building B) are joined by a second trunk.
- A full design write-up is in [docs/proposal.pdf](docs/proposal.pdf).

## IP addressing plan

Address block: `10.20.0.0/24` (private range). Subnets are placed largest first.
Each subnet's size allows for 10% growth plus three reserved addresses
(network address, gateway and broadcast).

| VLAN | Department | Subnet | Mask | Gateway | Device range |
|---|---|---|---|---|---|
| 11 | Creative | 10.20.0.0/26 | 255.255.255.192 | 10.20.0.1 | .2 – .62 |
| 41 | Guest Wi-Fi | 10.20.0.64/27 | 255.255.255.224 | 10.20.0.65 | .66 – .94 |
| 21 | Sales | 10.20.0.96/27 | 255.255.255.224 | 10.20.0.97 | .98 – .126 |
| 31 | Admin | 10.20.0.128/28 | 255.255.255.240 | 10.20.0.129 | .130 – .142 |
| 51 | Servers | 10.20.0.144/28 | 255.255.255.240 | 10.20.0.145 | .146 – .158 |

`10.20.0.160 – 10.20.0.255` is kept free for future departments.
The DNS server has a static address, `10.20.0.146`, so every device can always find it.

## Guest access control

The ACL `GUEST-BLOCK` is applied inbound on R1's guest sub-interface (`Gi0/0.40`).
Rules are checked from top to bottom:

```
permit udp 10.20.0.64 0.0.0.31 host 10.20.0.146 eq domain   ! guests may use DNS
deny   ip  10.20.0.64 0.0.0.31 10.20.0.0 0.0.0.63           ! Creative (VLAN 10)
deny   ip  10.20.0.64 0.0.0.31 10.20.0.96 0.0.0.31          ! Sales (VLAN 20)
deny   ip  10.20.0.64 0.0.0.31 10.20.0.128 0.0.0.15         ! Admin (VLAN 30)
deny   ip  10.20.0.64 0.0.0.31 10.20.0.144 0.0.0.15         ! Servers (VLAN 50)
permit ip  any any                                          ! everything else (future internet access)
```

Each deny line covers one staff subnet, so guests can still reach their own gateway (10.20.0.65).

## Test results

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | Every device receives an address by DHCP | ✅ Each VLAN's devices got addresses from the right pool | [bindings](screenshots/test-dhcp-bindings.png) |
| 2 | PCs in the same VLAN ping each other (Creative, Sales and Admin) | ✅ Replies with TTL=128, which shows the traffic stayed on the switch and did not pass through R1 | [Creative](screenshots/test-same-vlan-creative.png), [Sales](screenshots/test-same-vlan-sales.png), [Admin](screenshots/test-same-vlan-admin.png) |
| 3 | Creative pings Sales, Admin and Servers (other VLANs) | ✅ Replies with TTL=127, which shows the traffic was routed through R1 | [Sales](screenshots/test-inter-vlan-ping.png), [Admin](screenshots/test-creative-to-admin.png), [Servers](screenshots/test-creative-to-servers.png) |
| 4 | Staff PC pings `files.harbourlens.local` | ✅ Name resolved to 10.20.0.146 and replied | [ping](screenshots/test-dns-ping.png) |
| 5 | Guest laptop joins Wi-Fi with WPA2 | ✅ The access point uses WPA2-PSK with AES on SSID `HarbourLens-Guest`, and the laptop received 10.20.0.67 from the guest pool | [AP settings](screenshots/ap-wpa2-settings.png), [bindings](screenshots/test-dhcp-bindings.png) |
| 6 | Guest laptop pings the server (10.20.0.146) | ✅ Blocked: "Destination host unreachable" from the guest gateway | [blocked (before fix)](screenshots/test-guest-blocked.png), [blocked after fix](screenshots/test-guest-server-blocked-after-fix.png), [ACL matches (before fix)](screenshots/test-acl-matches.png), [ACL after fix](screenshots/test-acl-after-fix.png) |
| 7 | Guest laptop pings its own gateway (10.20.0.65) | ✅ Four replies, 0% loss. This failed with the first ACL, which blocked the whole /24 | [ping](screenshots/test-guest-gateway.png) |
| 8 | Guest laptop resolves `files.harbourlens.local` | ✅ Resolved to 10.20.0.146. The first query timed out, then the answer came back | [nslookup](screenshots/test-guest-nslookup.png) |
| 9 | Guest laptop pings a staff PC (10.20.0.98) | ✅ Blocked: "Destination host unreachable" from the guest gateway | [blocked](screenshots/test-guest-staff-blocked.png) |
| 10 | Guest laptop opens `http://files.harbourlens.local` in the web browser | ✅ Blocked: the browser shows "Request Timeout". The ACL only allows DNS for guests, so web access is blocked. The web service itself is on | [guest browser](screenshots/test-guest-web-blocked.png), [HTTP on](screenshots/test-dns-server-http.png) |
| 11 | Staff PC opens `http://files.harbourlens.local` in the web browser | ✅ The web page loads | [web page](screenshots/test-web-staff-files.png) |
| 12 | Staff PC opens `http://10.20.0.146` in the web browser | ✅ The web page loads, so the web server works without DNS | [web page by IP](screenshots/test-web-server-by-ip.png) |

> **Note:** The access point's settings are not exported in `configs/`, so the WPA2 setting is shown in a screenshot instead. The pass phrase is hidden.

## Problems I hit and how I fixed them

**Planning the subnets**
- My first IP plan had the block boundaries wrong. I gave Sales the range .65 to .95 and used .96 as
  its broadcast, when a /27 that starts at 64 actually ends at 95. I also started Admin at .131 because
  I added the 3 reserved addresses to the starting point instead of counting them inside the block.
  I fixed this by using one rule for every subnet: the network address is the start, the gateway is
  start + 1, and the broadcast is start + size − 1. The next subnet begins right after that.
- I first wanted to give Sales a /25. The maths worked, but it would have used 128 addresses for
  22 devices and left no room for new departments. I learned to choose the smallest subnet that fits
  after adding growth.

**Building the topology**
- I first connected the router to both switches, and I used the automatic cable tool, which picked
  random ports. Neither matched my port plan, so the configuration would not have lined up later.
  I rewired it as one trunk from R1 to SW-A and one from SW-A to SW-B, using straight-through and
  cross-over cables on the exact ports in my plan.
- I connected the guest laptop to a switch with a cable, but guests are meant to use Wi-Fi.
  I removed the cable, swapped the laptop's network card for a wireless card, and connected it to the
  access point with WPA2.

**Configuring the devices**
- A typo in `show vlan brief` gave an "invalid input" error, and typing `end` when I was already out of
  configuration mode froze the CLI. IOS was treating the unknown word as a hostname and trying to look
  it up with DNS. I added `no ip domain-lookup` on R1 and SW-A to stop the freeze.
- I misspelled VLAN 50's name as "Severs" on SW-B and corrected it with `vlan 50` and `name Servers`.
- When I set up router-on-a-stick, I typed the settings for VLANs 30, 40 and 50 while still inside
  `Gi0/0.20`, so each one replaced the last. Sales lost its gateway. I fixed it by entering each
  sub-interface with its own `interface` command and checked the result with `show ip interface brief`.

**Guest access control**
- My first guest ACL denied the whole 10.20.0.0/24, not just the staff subnets. That range also
  includes the router's own address for guests (10.20.0.65), so guests could not ping their gateway.
  The rule was supposed to block staff subnets only. I replaced it with one deny line per staff subnet
  and tested the gateway, the DNS lookup and a staff PC again.

**Testing**
- The first ping between VLANs timed out before the replies came through. This is normal: the devices
  first have to learn each other's hardware addresses (ARP).
- The guest laptop received .67 instead of .66. I checked `show ip dhcp binding` and
  `show ip dhcp conflict` and found no conflict, so this was not a fault.

## Future improvements

- Limit each trunk to the VLANs it needs (`switchport trunk allowed vlan 10,20,30,40,50`)
- Secure device access: an `enable secret`, local users, SSH instead of VTY lines that require login but have no password set, and password encryption
- Add internet access with NAT on R1
- Port security on access ports and shutting down unused ports
- Redundancy: a second uplink and a layer-3 switch instead of router-on-a-stick

## Files

```
configs/       Running configs for R1, SW-A and SW-B
docs/          Design proposal and traffic-flow animation
screenshots/   Topology and test evidence
HarbourLens-Network.pkt   Packet Tracer file
```

VLAN names and IDs are stored in `vlan.dat` on each switch, so they do not appear in the exported configs. They are shown in the `show vlan brief` output for [SW-A](screenshots/sw-a-vlan-brief.png) and [SW-B](screenshots/sw-b-vlan-brief.png).

## Built with

Cisco Packet Tracer · Cisco IOS · Cisco 2911 router · Cisco 2960 switches

