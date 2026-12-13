# Recorded Verification Results

These results were provided during configuration verification.

## ACL

```text
Standard IP access list 10
    10 permit 192.168.10.0 0.0.0.255
```

## NAT statistics

```text
Total translations: 3 (3 static, 0 dynamic, 0 extended)

Outside Interfaces: FastEthernet0/1
Inside Interfaces: FastEthernet0/0

Hits: 9  Misses: 16
Expired translations: 12

Dynamic mappings:

-- Inside Source
access-list 10 pool PUBLIC_IPs refCount 0

 pool PUBLIC_IPs: netmask 255.255.255.240
       start 203.1.1.6 end 203.1.1.10
       type generic, total addresses 5, allocated 0 (0%), misses 0
```

## NAT translations at that point

```text
Pro  Inside global     Inside local       Outside local      Outside global
---  203.1.1.3         192.168.10.11      ---                ---
---  203.1.1.4         192.168.10.12      ---                ---
---  203.1.1.5         192.168.10.13      ---                ---
```

## Interpretation

- ACL 10 was present.
- The `PUBLIC_IPs` pool and its `/28` mask and address range were displayed in NAT statistics.
- The dynamic mapping linked ACL 10 to `PUBLIC_IPs`.
- Three Static NAT translations were present.
- At the time this output was captured, there were zero dynamic translations and zero pool addresses allocated.

Add the later PC ping results and updated NAT translation output here after testing. Do not label traffic testing as successful unless the ping and translation outputs confirm it.
