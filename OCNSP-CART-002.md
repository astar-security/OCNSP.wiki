# Audit QoS/QoE capabilities

## Scope
The production servers and network equipment must be monitored in a way that permits to be warned when:
- the machine does not respond anymore (shutdown, network unplugged, ...)
- the machine's disk space is saturated
- the machine's CPU/GPU usage is saturated (mining cryptocurrencies, ...)
- the machine's network capabilities are saturated 

## Assessment

The QoS/QoE can be monitored through tools like nagios/centreon/PRTG.

Most of the time, the protocol used is `SNMP` with poor security configuration.

The auditor must check the following:
- Is the protocol used safe and well configured
- Are the credentials not predictable
- Are the permission of the used account restricted enough

# Review end point encryption

Assert that end point supports are well encrypted.  

## Loot and pivoting
Poor credential can lead to information disclosure about the internal configuration of the asset.  
Especially for switches and routers, this can permit to dump the list of VLans.  
The `snmp-enum` of `metasploit` is a useful way of dumping those data.

Poor credential can also lead to configuration tampering (using SNMP write).

## Criticality
Bad configured QoS can lead to overtaking of the monitored assets.

## Fix
```diff
- Contribution needed
```

## Resources
```diff
- Contribution needed
```
