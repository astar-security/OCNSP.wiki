# Audit security alert capabilities
The company must be able to detect the compromise of the assets in its network.  
Depending on the maturity of the information security processes, the monitored perimeter should be more or less expanded.  

## Baseline
At least, 3 events should raise a security alert to the administrators : 
* Multiple failed login attempts against corporate account(s)
* Every hit on a "DENY" rule of the firewall from the internal network
* Every alert of the Antivirus endpoint agent

A minimal threshold can be set to avoid email flooding (5 hits are a quite realistic value).  

These main alerts must be investigated in less than 24 hours by the IT team.

## Intermediate

## Advanced