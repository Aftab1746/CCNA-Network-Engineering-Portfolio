# Verification Record

## Confirmed from supplied command output

### R1 routing table
- Connected: `192.168.10.0/24` via FastEthernet0/0
- Connected: `203.1.1.0/24` via FastEthernet0/1
- Default route: `0.0.0.0/0` via `203.1.1.2`

### R1 static NAT table
| Inside global | Inside local |
|---|---|
| 203.1.1.3 | 192.168.10.11 |
| 203.1.1.4 | 192.168.10.12 |
| 203.1.1.5 | 192.168.10.13 |

### R1 NAT statistics after Server1 traffic
- Total translations: 7
- Static translations: 3
- Dynamic/temporary extended translations: 4
- Hits: 3
- Misses: 8
- Inside interface: FastEthernet0/0
- Outside interface: FastEthernet0/1

### Server ping tests supplied
| Source | Destination | Replies | Loss |
|---|---|---:|---:|
| Server2 | 8.8.8.8 | 3/4 | 25% |
| Server3 | 8.8.8.8 | 3/4 | 25% |

The first echo request timed out and the following three received replies in each supplied test. This may occur during initial ARP resolution in Packet Tracer, but the output alone does not prove the exact cause.

## Add your own final evidence
- [ ] Final repeat ping from Server1 (ideally 4/4)
- [ ] Final repeat ping from Server2 (ideally 4/4)
- [ ] Final repeat ping from Server3 (ideally 4/4)
- [ ] R2 route table showing route to `192.168.10.0/24`
- [ ] Outside-to-inside test for `203.1.1.3`, `.4`, and `.5`, if performed
