# Multi-Area OSPF with RIP and EIGRP Redistribution

## Overview
A Cisco Packet Tracer lab with 14 routers. OSPF runs in a backbone area (Area 0) and three regular areas (10, 20, 30). Routes are exchanged with a RIPv2 network and an EIGRP network.

## Objectives
- Build a multi-area OSPF network
- Redistribute between OSPF and RIPv2, and between OSPF and EIGRP
- Verify end-to-end connectivity between routing domains

## Network Topology
![Topology](Screenshots/Topology.png)

| Section | Routers | LANs |
|---|---|---|
| Area 0 (backbone) | R10 and three ABRs | - |
| Area 10 | R31, R32 (ASBR), ABR-Area10 | 192.168.10.0, 192.168.20.0 |
| Area 20 | R22, R21 (ASBR), R20 (ABR) | 192.168.40.0, 192.168.30.0 |
| Area 30 | R50, R60, R40 (ABR) | 192.168.50.0, 192.168.60.0 |
| RIPv2 | RIP_Router, Router2 | 192.168.70.0, 192.168.15.0 |
| EIGRP AS 1 | EIGRP_Router, Router3 | 192.168.80.0, 192.168.25.0 |

All LANs are /24. Router LAN interfaces use host `.100`.

## WAN Addressing (/8 as configured)
| Network | Side A | Side B |
|---|---|---|
| 10.0.0.0 | R10 Fa0/0 10.1.1.1 | R20 Fa0/0 10.1.1.2 |
| 11.0.0.0 | R10 Fa0/1 11.1.1.1 | ABR-Area10 Fa0/0 11.1.1.2 |
| 70.0.0.0 | R10 Fa1/0 70.1.1.1 | R40 Fa0/0 70.1.1.2 |
| 30.0.0.0 | ABR-Area10 Fa0/1 30.1.1.1 | R31 Fa0/0 30.1.1.2 |
| 40.0.0.0 | ABR-Area10 Fa1/0 40.1.1.1 | R32 Fa0/0 40.1.1.2 |
| 20.0.0.0 | R20 Fa0/1 20.1.1.1 | R22 Fa0/0 20.1.1.2 |
| 21.0.0.0 | R20 Fa1/0 21.1.1.1 | R21 Fa0/0 21.1.1.2 |
| 50.0.0.0 | R40 Fa0/1 50.1.1.1 | R50 Fa0/0 50.1.1.2 |
| 60.0.0.0 | R40 Fa1/0 60.1.1.1 | R60 Fa0/0 60.1.1.2 |
| 110.0.0.0 | R32 Fa1/0 110.1.1.1 | RIP_Router Fa0/1 110.1.1.2 |
| 90.0.0.0 | RIP_Router Fa1/0 90.1.1.1 | Router2 Fa0/0 90.1.1.2 |
| 120.0.0.0 | R21 Fa1/0 120.1.1.1 | EIGRP_Router Fa0/1 120.1.1.2 |
| 91.0.0.0 | EIGRP_Router Fa1/0 91.1.1.1 | Router3 Fa0/0 91.1.1.2 |

## Technologies
OSPF (multi-area), RIPv2, EIGRP, route redistribution, extended ACL, loopback router IDs.

## Key Configuration
OSPF and RIP (R32):
```
router ospf 3
 redistribute rip subnets
router rip
 redistribute ospf 3 metric 1
```
OSPF and EIGRP (R21):
```
router ospf 2
 redistribute eigrp 1 subnets
router eigrp 1
 redistribute ospf 2 metric 1 1 1 1 1
```
Full files: [Configuration](Configuration/). Switch configurations are not included.

## Verification
| Test | Result |
|---|---|
| OSPF and EIGRP neighbors (checked routers) | PASS |
| Redistributed routes in routing tables | PASS |
| PC16 to EIGRP, Area 20 and Area 30 | PASS |
| Traceroute from RIP to EIGRP | PASS |
| Extended ACL 111 | PENDING |

![Ping EIGRP and Area 30](Screenshots/Ping-EIGRP-and-Area30.png)
![Ping Area 20](Screenshots/Ping-Area20.png)
![Traceroute](Screenshots/Tracert-RIP-to-EIGRP.png)

Details: [Verification-Results.txt](Verification/Verification-Results.txt)

## Troubleshooting
**Problem:** `40.0.0.0/8` was used on two different links (Area 10 and Area 0).
**Fix:** The R10 to R40 link was changed to `70.0.0.0/8` and the OSPF network statements were updated.
**Result:** R40 formed FULL adjacencies on all three links.

## Possible Improvements (not applied)
- Use /30 masks on point-to-point links
- Use a realistic EIGRP seed metric, for example `100000 100 255 1 1500`
- Use `enable secret` and stronger passwords
- Give unique hostnames to the three routers named `Router`

## Learning Outcomes
- Roles of backbone routers, ABRs and ASBRs
- OSPF process IDs are local, while area IDs must match on a link
- Why redistribution needs a seed metric
- How duplicate addressing is found from routing and interface output

## Project Files
- [Packet Tracer file](Packet-Tracer/MultiArea-OSPF-Redistribution.pkt)
- [Configurations](Configuration/)
- [Verification](Verification/)
