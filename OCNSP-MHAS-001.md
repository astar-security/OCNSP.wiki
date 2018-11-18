#  Look for services based on clear text protocols

## Assessment
### Passive discovery
```diff
- Contribution needed
```

### Active discovery
#### Services
Use network scanner to discover unsecured protocol like:
* simple HTTP without TLS and without redirection to 443
* telnet, rsh, rlogin instead of SSH
* SNMP (version 1 and 2 send credential in cleartext, version 3 is less unsecure, but not perfect)
* POP3, IMAP, SMTP (instead of POPS, IMAPS, SMTPS)
* Netbios (instead of DNS)

#### Communications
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

## Loot and discovery
### Password reuse
Pretty straightforward:
* SNMP communities can be reused to dump internal config (with metasploit\snmp_enum). `private` community can lead to configuration alteration for specific POC demonstration
* telnet against network equipment
* FTP password to steal data or upload malicious files
* HTTP Basic auth without TLS to take over Web app
* ...

### Session token reuse
It's not uncommon to observe simple HTTP communication. Most of the times, the session cookie can be manually set to impersonate the user session and access to its privileges on the Web app.