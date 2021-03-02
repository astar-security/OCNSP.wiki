# Audit Detection capabilities

## Audit QoS/QoE capabilities

### Scope
The production servers and network equipment must be monitored in a way that permits to be warned when:
- the machine does not respond anymore (shutdown, network unplugged, ...)
- the machine's disk space is saturated
- the machine's CPU/GPU usage is saturated (mining cryptocurrencies, ...)
- the machine's network capabilities are saturated 

### Assessment

The QoS/QoE can be monitored through tools like nagios/centreon/PRTG.

Most of the time, the protocol used is `SNMP` with poor security configuration.

The auditor must check the following:
- Is the protocol used safe and well configured
- Are the credentials not predictable
- Are the permission of the used account restricted enough

### Loot and pivoting
Poor credential can lead to information disclosure about the internal configuration of the asset.  
Especially for switches and routers, this can permit to dump the list of VLans.  
The `snmp-enum` of `metasploit` is a useful way of dumping those data.

Poor credential can also lead to configuration tampering (using SNMP write).

Some monitoring tool could leak password by trying to scan and connect to assets (lansweeper and SSH).

### Criticality
Bad configured QoS can lead to overtaking of the monitored assets.

## Audit logging capabilities
TODO

## Audit security alert capabilities
The company must be able to detect the compromise of the assets in its network.  
Depending on the maturity of the information security processes, the monitored perimeter should be more or less expanded.  

### Baseline
At least, 3 events should raise a security alert to the administrators : 
* Multiple failed login attempts against corporate account(s)
* Every hit on a "DENY" rule of the firewall from the internal network
* Every alert of the Antivirus endpoint agent

A minimal threshold can be set to avoid email flooding (5 hits are a quite realistic value).  

These main alerts must be investigated in less than 24 hours by the IT team.

### Intermediate

### Advanced