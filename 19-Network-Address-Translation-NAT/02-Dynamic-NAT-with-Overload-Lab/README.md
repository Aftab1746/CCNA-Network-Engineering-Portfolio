# Dynamic NAT with Overload (PAT) — Cisco Packet Tracer Lab

**Project:** Dynamic NAT with Overload (PAT)  
**Platform:** Cisco Packet Tracer  
**NAT Router:** R1 (Cisco 2811)  
**ISP Simulation Router:** R2 (Cisco 2811)  
**LAN:** `192.168.10.0/24`  
**WAN subnet in the topology:** `203.1.1.0/28`

## 1. Lab objective

Configure Dynamic NAT with Overload (Port Address Translation) on R1 so that devices in the inside LAN can share public addresses from a configured NAT pool when communicating with an outside destination.

This is a separate project from the earlier Static NAT and DHCP lab. The existing Static NAT entries for the three servers are included as pre-existing configuration and are retained.

## 2. Topology and addressing

| Device / interface | IP address | Purpose |
|---|---:|---|
| R1 Fa0/0 | `192.168.10.100/24` | Inside LAN gateway; NAT inside |
| R1 Fa0/1 | `203.1.1.1/28` | WAN interface; NAT outside |
| R2 Fa0/0 | `203.1.1.2/28` | ISP-side router interface |
| R2 Loopback1 | `8.8.8.8/32` | Outside ping destination |
| Server1 | `192.168.10.11` | Existing Static NAT |
| Server2 | `192.168.10.12` | Existing Static NAT |
| Server3 | `192.168.10.13` | Existing Static NAT |
| Dynamic NAT pool | `203.1.1.6–203.1.1.10` | Five public addresses |

The topology uses `203.1.1.0/28`, whose subnet mask is `255.255.255.240`. The usable address range is `203.1.1.1–203.1.1.14`.

**Address allocation:** R1 uses `.1`, R2 uses `.2`, and the existing Static NAT mappings use `.3`, `.4`, and `.5`. The Dynamic NAT pool uses `.6` through `.10`.

## 3. Dynamic NAT configuration on R1

### Step 1 — Select the inside source subnet

```cisco
access-list 10 permit 192.168.10.0 0.0.0.255
```

This standard ACL matches source addresses in `192.168.10.0/24`.

### Step 2 — Create the public address pool

```cisco
ip nat pool PUBLIC_IPs 203.1.1.6 203.1.1.10 netmask 255.255.255.240
```

This creates a pool named `PUBLIC_IPs` containing five addresses.

### Step 3 — Associate the ACL with the pool and enable overload

```cisco
ip nat inside source list 10 pool PUBLIC_IPs overload
```

The `overload` keyword enables PAT, allowing multiple inside devices to share public IP addresses using transport-layer ports or other translation identifiers.

## 4. Existing NAT configuration retained on R1

The following Static NAT entries were configured earlier and remain separate from the Dynamic NAT pool:

```cisco
ip nat inside source static 192.168.10.11 203.1.1.3
ip nat inside source static 192.168.10.12 203.1.1.4
ip nat inside source static 192.168.10.13 203.1.1.5
```

NAT interface roles:

```cisco
interface fastEthernet 0/0
 ip nat inside

interface fastEthernet 0/1
 ip nat outside
```

## 5. ISP simulation and routing context

R2 was used to simulate an outside destination:

```cisco
interface fastEthernet 0/0
 ip address 203.1.1.2 255.255.255.240
 no shutdown

interface loopback 1
 ip address 8.8.8.8 255.255.255.255
```

R1's default route used in the lab:

```cisco
ip route 0.0.0.0 0.0.0.0 203.1.1.2
```

For return routing in the simulation, R2 needs a route to the inside LAN via R1 if the chosen test requires it:

```cisco
ip route 192.168.10.0 255.255.255.0 203.1.1.1
```

## 6. Verification commands

Run these commands on R1 from privileged EXEC mode:

```cisco
show access-lists
show ip nat statistics
show ip nat translations
show running-config
```

The Packet Tracer IOS used in this lab exposes `show ip nat statistics` and `show ip nat translations` under `show ip nat ?`. It does not expose `show ip nat pool`; pool information is visible in the `Dynamic mappings` section of `show ip nat statistics`.

### Recorded configuration-verification output

The following was observed after configuring the ACL, pool, and overload rule, before the PC ping tests were supplied:

```text
Standard IP access list 10
    10 permit 192.168.10.0 0.0.0.255
```

```text
Total translations: 3 (3 static, 0 dynamic, 0 extended)

Outside Interfaces: FastEthernet0/1
Inside Interfaces: FastEthernet0/0

Dynamic mappings:

-- Inside Source
access-list 10 pool PUBLIC_IPs refCount 0
 pool PUBLIC_IPs: netmask 255.255.255.240
       start 203.1.1.6 end 203.1.1.10
       type generic, total addresses 5, allocated 0 (0%), misses 0
```

The translation table at that point contained the three existing Static NAT entries:

```text
Pro  Inside global     Inside local       Outside local      Outside global
---  203.1.1.3         192.168.10.11      ---                ---
---  203.1.1.4         192.168.10.12      ---                ---
---  203.1.1.5         192.168.10.13      ---                ---
```

**Testing status:** The ACL, NAT pool, and Dynamic NAT with Overload rule were present in the router's configuration and the NAT statistics displayed the dynamic mapping. The recorded output above showed zero dynamic translations at that moment. Add the results of your subsequent PC ping tests and updated NAT translations/statistics screenshots to the Screenshots folder before presenting the lab as traffic-tested.

## 7. Suggested screenshot evidence

Save your screenshots in `03-Screenshots/`:

1. Complete Packet Tracer topology.
2. R1 ACL verification: `show access-lists`.
3. R1 NAT statistics showing the `PUBLIC_IPs` dynamic mapping.
4. PC ping test to `8.8.8.8`.
5. R1 NAT translations after the PC test.
6. R1 running configuration showing the ACL, NAT pool, and overload command.
7. R2 interface and loopback status, if included in your evidence.

Use clear filenames, for example:

- `01-Topology.png`
- `02-ACL-Verification.png`
- `03-Dynamic-NAT-Statistics.png`
- `04-PC-Ping-Test.png`
- `05-NAT-Translations.png`
- `06-R1-NAT-Configuration.png`

## 8. Packet Tracer file

Place your final `.pkt` file in `04-Packet-Tracer-File/`.

Suggested filename:

`Dynamic-NAT-with-Overload-Lab.pkt`

## 9. Important notes

- The ACL matches the entire `192.168.10.0/24` subnet, not only the seven PCs. Therefore, other devices in that subnet, including laptops and servers, also match the ACL for this dynamic NAT rule.
- The three existing Static NAT mappings use public addresses `.3`, `.4`, and `.5`, outside the Dynamic NAT pool `.6–.10`.
- The pool contains five public IP addresses. With `overload`, multiple inside devices can share an address.
- Keep the WAN interface addressing consistent with the `/28` topology. The interface mask should be `255.255.255.240` on both R1 Fa0/1 and R2 Fa0/0.
