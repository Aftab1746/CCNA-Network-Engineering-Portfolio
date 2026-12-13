# Extended ACL – Department-Based Network Access Control

## Project Overview

This Cisco Packet Tracer project demonstrates how Extended Access Control Lists (ACLs) filter network traffic based on source IP addresses, destination IP addresses, protocols, and TCP port numbers.

The topology contains three Cisco routers, four LAN segments, four switches, six PCs, and two servers (HTTP and FTP). EIGRP AS 1 provides routing between the networks.

The lab demonstrates traffic filtering for IT, Admin, and Sales departments.

**Project status:** Configurations, ACL counters, and selected end-device tests are documented. Some application-level tests and configuration improvements remain pending.

## Learning Objectives

- Configure and apply named Extended ACLs.
- Filter Telnet and SSH traffic using TCP port numbers.
- Permit or deny traffic based on source and destination addresses.
- Control HTTP, FTP, HTTPS, and ICMP traffic.
- Apply ACLs inbound on LAN-facing router interfaces.
- Verify ACL operation using Cisco IOS commands.
- Troubleshoot connectivity and ACL behavior.

## Network Topology

| Department / Segment | Network | Gateway |
|---|---|---|
| IT | `192.168.10.0/24` | `192.168.10.100` |
| Sales | `192.168.30.0/24` | `192.168.30.100` |
| Admin | `192.168.20.0/24` | `192.168.20.100` |
| Servers | `40.0.0.0/8` | `40.1.1.100` |
| Left–Central link | `10.0.0.0/8` | `10.1.1.2` / `10.1.1.1` |
| Central–Right link | `20.0.0.0/8` | `20.1.1.1` / `20.1.1.2` |

### End-Device IP Addressing

| Device | IP Address |
|---|---|
| IT-PC1 | `192.168.10.1` |
| IT-PC2 | `192.168.10.2` |
| ADMIN-PC1 | `192.168.20.1` |
| ADMIN-PC2 | `192.168.20.2` |
| SALES-PC1 | `192.168.30.1` |
| SALES-PC2 | `192.168.30.2` |
| HTTP Server | `40.1.1.1` |
| FTP Server | `40.1.1.2` |

See `Screenshots/topology.webp` for the topology image.

## Routing Configuration

EIGRP autonomous system 1 is configured on all three routers.

The supplied configurations include:

- EIGRP network statements.
- `no auto-summary`.
- Routing between the department and server networks.

## Extended ACL Policies

### 1. IT Department – ACL_IT_POLICY

**Router:** Left-Router  
**Interface:** FastEthernet0/1  
**Direction:** Inbound

| Source | Traffic | Action |
|---|---|---|
| IT-PC1 (`192.168.10.1`) | Telnet (TCP/23) | Deny |
| IT-PC2 (`192.168.10.2`) | SSH (TCP/22) | Deny |
| Other IP traffic | Any destination | Permit |

### 2. Admin Department – ACL_Block_Policy

**Router:** Central-Router  
**Interface:** FastEthernet1/1  
**Direction:** Inbound

The supplied ACL includes these restrictions:

- Denies selected FTP-related TCP traffic from ADMIN-PC1.
- Denies HTTP traffic from ADMIN-PC1 to the HTTP server.
- Denies HTTPS traffic from ADMIN-PC2 to the `40.0.0.0/8` server network.
- Denies ICMP traffic from ADMIN-PC2 to the HTTP server.
- Permits remaining IP traffic.

**Configuration note:** Some FTP-related entries target the HTTP server, and there are overlapping port restrictions. The ICMP rule blocks all ICMP traffic to the specified server, not only ping echo requests. Review these rules before treating the policy as a final production design.

### 3. Sales Department – Sales_Block_Policy

**Router:** Central-Router  
**Interface:** FastEthernet1/0  
**Direction:** Inbound

| Source | Destination | Service | Action |
|---|---|---|---|
| SALES-PC1 | HTTP Server | HTTP (TCP/80) | Permit |
| SALES-PC2 | FTP Server | FTP control (TCP/21) | Permit |
| Other traffic | Any destination | IP | Deny |

The final `deny ip any any` blocks all traffic that does not match the two permit statements, including ICMP.

**Important:** Permitting FTP control traffic on TCP/21 does not automatically verify FTP data transfers.

## ACL Placement

| Router | Interface | ACL | Direction |
|---|---|---|---|
| Left-Router | FastEthernet0/1 | ACL_IT_POLICY | Inbound |
| Central-Router | FastEthernet1/1 | ACL_Block_Policy | Inbound |
| Central-Router | FastEthernet1/0 | Sales_Block_Policy | Inbound |

## Verification Results

### Sales-PC2

- Ping to FTP Server (`40.1.1.2`): Failed.
- FTP connection to FTP Server: Successful login.

### Sales-PC1

- Ping to HTTP Server (`40.1.1.1`): Failed.
- FTP connection attempt to HTTP Server: Timed out.
- HTTP browser test: Pending.

The failed ping tests are consistent with the Sales ACL denying ICMP traffic.

### ACL Match Counters

The supplied `show ip access-lists` output records matches on both Admin and Sales ACL entries.

Examples:

| ACL Entry | Matches |
|---|---:|
| Admin-PC1 to HTTP Server, FTP port 21 | 24 |
| Admin-PC1 to FTP Server, FTP port 21 | 12 |
| Admin-PC1 to HTTP Server, HTTP port 80 | 36 |
| Admin-PC2 HTTPS restriction | 49 |
| Admin-PC2 ICMP restriction | 8 |
| Sales-PC1 HTTP permit | 6 |
| Sales-PC2 FTP permit | 8 |
| Sales default deny | 103 |

Match counters show that packets matched ACL entries. They do not independently prove successful application-level communication.

## Configuration Review and Limitations

1. Credentials have been redacted from the supplied Left-Router configuration. Never publish real passwords, enable secrets, or private keys.
2. Review the Admin ACL's FTP-related destinations and overlapping rules.
3. The Admin ICMP rule blocks all ICMP traffic to the HTTP server.
4. The Sales ACL denies all traffic except its two explicitly permitted TCP flows.
5. The supplied router-to-router links and server LAN use broad `/8` masks. These are retained as part of the original lab; appropriately sized subnets would be preferable in a redesigned topology.
6. The Right-Router configuration was not included in the supplied project files.
7. The HTTP browser test from Sales-PC1 remains to be completed.

## Useful Cisco IOS Verification Commands

```cisco
show running-config
show ip route
show ip eigrp neighbors
show ip access-lists
show ip interface
```

## Project Structure

```text
02-Extended-ACL-Lab/
├── README.md
├── Configurations/
│   ├── Central-Router.txt
│   ├── Left-Router.txt
│   └── Central-Router-ACL-Verification.txt
├── Packet-Tracer/
│   └── Extended-ACL-Topology.pkt
├── Screenshots/
│   └── topology.webp
└── Verification/
    └── End-Device-Test-Results.txt
```

## Skills Practiced

Cisco IOS CLI • IPv4 Addressing • EIGRP • Named Extended ACLs • TCP Port Filtering • ICMP Filtering • ACL Placement and Direction • Packet Tracer Troubleshooting

## Author

Aftab Burki  
Computer Science Graduate | Aspiring Network Engineer

This project is part of my hands-on CCNA Network Engineering portfolio.