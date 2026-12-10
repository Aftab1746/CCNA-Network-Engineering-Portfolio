# 07 – DHCP and APIPA (Cisco Packet Tracer)

## Overview
A single LAN (`192.168.10.0/24`) where a Cisco 2811 router works as the **DHCP server** for wired PCs and wireless laptops. The lab also tests **APIPA**, the self-assigned address a client uses when no DHCP server answers.

## Objectives
- Configure a Cisco IOS DHCP pool with excluded addresses, default gateway and DNS server
- Provide automatic addressing to wired and wireless clients
- Verify leases and connectivity
- Observe APIPA behaviour and DHCP recovery

## Topology
![Topology](Screenshots/topology.png)

> This screenshot was taken before the server address was changed. The server is now `192.168.10.11`, not `.50`.

## Devices
| Device | Qty | Role |
|---|---|---|
| Cisco 2811 router | 1 | Default gateway and DHCP server |
| Cisco 2960-24TT switch | 1 | LAN access |
| Server-PT | 1 | Server, advertised to clients as DNS |
| AccessPoint-PT | 1 | Wireless access |
| PC-PT | 5 | Wired clients |
| Laptop-PT | 3 | Wireless clients |

## IP Addressing
| Device | Switch port / link | IP address | Method |
|---|---|---|---|
| Router0 Fa0/0 | Fa0/1 | 192.168.10.100/24 | Static |
| Server0 | Fa0/7 | 192.168.10.11 | Static |
| PC (name hidden in screenshot) | Fa0/2 | 192.168.10.7 | DHCP |
| PC1 | Fa0/3 | 192.168.10.1 | DHCP |
| PC2 | Fa0/4 | 192.168.10.6 | DHCP |
| PC3 | Fa0/5 | 192.168.10.2 | DHCP |
| PC4 | Fa0/6 | 192.168.10.8 | DHCP |
| Access Point0 | Fa0/8 | – | – |
| Laptop0 | Wireless | 192.168.10.4 | DHCP |
| Laptop1 | Wireless | 192.168.10.5 | DHCP |
| Laptop2 | Wireless | 192.168.10.3 | DHCP |

PC1's address was verified on the device. Other client addresses come from the topology labels.

## DHCP Configuration
```
ip dhcp excluded-address 192.168.10.10 192.168.10.20
ip dhcp pool 192-net
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.100
 dns-server 192.168.10.11
```

No routing protocol is used because there is only one network.

## Issue Found and Fixed
The server first used `192.168.10.50`, which was inside the DHCP range and not excluded. This risked an IP conflict. The server was moved to `.11` (inside the excluded range) and the pool's DNS server was updated to match.

## Test Results
| Test | Result |
|---|---|
| Router interface up/up (initial check) | PASS |
| DHCP leases on router (8 clients, before the server change) | PASS |
| PC1 DHCP release and renew | PASS |
| PC1 to router `.100` | PASS |
| PC1 to server `.11` | PASS |
| PC1 to Laptop0 `.4` | PASS |
| APIPA (`169.254.x.x`) | PENDING – observed working, evidence not yet captured |
| DHCP recovery after APIPA | PENDING – observed working, evidence not yet captured |
| DNS name resolution | PENDING – not tested |

## Verification Commands
```
show ip interface brief
show ip dhcp pool
show ip dhcp binding
show running-config | section dhcp
ipconfig /release
ipconfig /renew
ipconfig /all
```

## Skills Learned
- How DHCP works: Discover, Offer, Request, Acknowledge (DORA)
- Planning excluded addresses for static devices
- Matching a client's MAC address to a router DHCP binding
- Recognising APIPA (`169.254.0.0/16`) as a sign that DHCP was not reached

## Tools
Cisco Packet Tracer, Cisco IOS 12.4
