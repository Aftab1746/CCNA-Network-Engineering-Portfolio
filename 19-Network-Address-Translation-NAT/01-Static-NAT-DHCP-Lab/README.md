# Static NAT and DHCP Lab — Cisco Packet Tracer

**Author:** Aftab Burki  
**Platform:** Cisco Packet Tracer  
**Router models:** Cisco 2811  
**Switch:** Cisco 2960  
**Lab status:** Completed by the learner; screenshots and the `.pkt` file are to be added.

## 1. Lab objective

Configure a small LAN with DHCP on R1, connect the LAN to an ISP-simulation router (R2), configure static NAT for three internal servers, and verify address translation and connectivity.

## 2. Topology and addressing

| Device / interface | IP address | Purpose |
|---|---|---|
| R1 Fa0/0 | 192.168.10.100/24 | Inside LAN gateway |
| R1 Fa0/1 | 203.1.1.1/24 | Outside/WAN link |
| R2 Fa0/0 | 203.1.1.2/24 | ISP-simulation WAN interface |
| R2 Loopback1 | 8.8.8.8/32 | Simulated outside destination |
| Server1 | 192.168.10.11/24 | Static NAT inside-local |
| Server2 | 192.168.10.12/24 | Static NAT inside-local |
| Server3 | 192.168.10.13/24 | Static NAT inside-local |

### Static NAT mappings

| Internal server | Inside local | Inside global |
|---|---|---|
| Server1 | 192.168.10.11 | 203.1.1.3 |
| Server2 | 192.168.10.12 | 203.1.1.4 |
| Server3 | 192.168.10.13 | 203.1.1.5 |

**Subnet-mask note:** The topology screenshot label was described as `203.1.1.0/28`, while the router interface configurations shown in the lab use `255.255.255.0` (`/24`). This documentation records the configured `/24`; update it if your final Packet Tracer file uses `/28`.

## 3. DHCP configuration

R1 provides DHCP for `192.168.10.0/24`. The range `192.168.10.11` through `192.168.10.20` is excluded so the server addresses can remain reserved.

The DHCP pool advertises:
- Default gateway: `192.168.10.100`
- DNS server: `8.8.8.8`

## 4. NAT roles

- R1 Fa0/0 is configured as `ip nat inside`.
- R1 Fa0/1 is configured as `ip nat outside`.
- Three static inside-local to inside-global mappings are configured.

## 5. Verification evidence recorded

The learner supplied the following outputs during the lab:

- R1 `show ip route` displayed connected routes for `192.168.10.0/24` and `203.1.1.0/24`, plus a default route via `203.1.1.2`.
- R1 `show ip nat statistics` displayed three static translations before traffic, and later showed active ICMP translations after Server1 ping traffic.
- R1 `show ip nat translations` displayed the three static mappings:
  - `203.1.1.3` ↔ `192.168.10.11`
  - `203.1.1.4` ↔ `192.168.10.12`
  - `203.1.1.5` ↔ `192.168.10.13`
- Server2 and Server3 each pinged `8.8.8.8` and received 3 replies out of 4 (25% packet loss) on the supplied test. The first request timed out; the remaining three received replies.
- Server1 generated ICMP NAT entries showing inside-local `192.168.10.11` translated to inside-global `203.1.1.3` while communicating with `8.8.8.8`.

**Evidence limitation:** The supplied conversation did not include a final successful 4/4 repeat ping, a final R2 `show ip route` output, or inbound ping tests from R2 to each public NAT address. Add those screenshots if you performed these checks. Do not label inbound NAT testing as verified unless you have the results.

## 6. Useful verification commands

Run on R1:
```cisco
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
show ip nat translations
show ip nat statistics
```

Run on R2:
```cisco
show ip interface brief
show ip route
```

From each server:
```text
ipconfig
ping 8.8.8.8
```

Optional outside-to-inside test from R2:
```cisco
ping 203.1.1.3
ping 203.1.1.4
ping 203.1.1.5
```

## 7. Screenshots to add

Place your actual Packet Tracer screenshots in `03-Screenshots/`. Suggested evidence:

1. Complete topology with device names and IP labels.
2. R1 `show ip interface brief`.
3. R1 `show ip route`.
4. R1 DHCP pool and DHCP bindings.
5. Server IP configuration (static server addresses and DHCP client settings as applicable).
6. R2 `show ip route` showing the return route to `192.168.10.0/24`.
7. R1 `show ip nat translations` showing all three static mappings.
8. R1 `show ip nat statistics`.
9. Server1 ping and corresponding ICMP NAT entries.
10. Server2 and Server3 ping results.
11. Outside-to-inside tests, if completed.

## 8. Packet Tracer file

Add your final `.pkt` file to `04-Packet-Tracer-File/`. It was not included in this ZIP because no `.pkt` attachment was supplied in this chat.

## 9. Suggested GitHub repository layout

You can upload this folder as a project directory in your existing networking portfolio. Keep the `.pkt` file, configuration text files, README, verification notes, and screenshots together so another learner or recruiter can follow the lab.
