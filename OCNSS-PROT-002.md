# Look for clear text communications

## Passive discovery
```diff
- Contribution needed
```

## Active discovery
Use Man in The Middle techniques to intercept internal traffic:
* ARP poisoning
* DHCP rogue server (try to answer before the real DHCP a push your IP as the gateway and/or DNS)
* ICMP redirect (send ICMP packet to pretend to be a better route to Internet (it's half-duplex))
* port stealing
* NDP (IPv6)

Best kown framework for wired MiTM are `ettercap` and `bettercap`: 
```
# bettercap -iface eth0
``` 