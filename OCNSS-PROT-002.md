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
Type `help` to interactively see available modules. `arp.spoff on` and `any.proxy on` are a good beginning.  
`set arp.spoof.internal true` and `set arp.spoof.target <IP_RANGE>` are useful. `<IP_RANGE>` is permissive with syntax: 10.1,2,3.1.1-254, 10.1.1.0/24, ... 