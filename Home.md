# Open Corporate Network Security Project (OCNSP) Testing Guide v0.4

### Defense in Depth approach
The security concept called _defense in depth_ postulates that each abstraction layer of the information system (from human to RJ45) must have its own security measures since none of them, alone, is infallible.
![all_the_layers_of_cybersecurity_from_premise_to_human](https://github.com/astar-security/OCNSP/assets/42293505/d4108de6-c427-402d-b11a-c0af3bffb39e)

## Knowledge: Cartography of the information system
([OCNSP-CART-001](https://github.com/astar-security/cheat/wiki/OCNSP-CART-001)) Audit network's cartography   
([OCNSP-CART-002](https://github.com/astar-security/cheat/wiki/OCNSP-CART-002)) Audit machines' cartography   
([OCNSP-CART-003](https://github.com/astar-security/cheat/wiki/OCNSP-CART-003)) Audit users' cartography  

## Anticipation: Policies & Procedures 
([OCNSP-ANPP-001](https://github.com/astar-security/cheat/wiki/OCNSP-ANPP-001)) Audit update policy  
([OCNSP-ANPP-002](https://github.com/astar-security/cheat/wiki/OCNSP-ANPP-002)) Audit acceptance policy  
([OCNSP-ANPP-003](https://github.com/astar-security/cheat/wiki/OCNSP-ANPP-003)) Audit configuration review policy  

## Physical protection
([OCNSP-PHYS-001](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-001)) Review physical entrances of the buildings  
([OCNSP-PHYS-002](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-002)) Enumerate physical access of Layer 1  
([OCNSP-PHYS-003](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-003)) Test access to server room and patch bay  
([OCNSP-PHYS-004](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-004)) Test access to sensitive assets  
([OCNSP-PHYS-005](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-005)) Test network access through outdoor equipment  
([OCNSP-PHYS-006](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-006)) Test WiFi security  
([OCNSP-PHYS-007](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-007)) Test Network Access Control mechanisms  

## Network security
![the_topic_of_network_in_cybersecurity](https://github.com/astar-security/OCNSP/assets/42293505/8f2ef4e7-bf3c-4fe9-8466-5b7f75e0549a)

([OCNSP-NETW-001](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-001)) Test known vulnerabilities due to outdated firmware  
([OCNSP-NETW-002](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-002)) Test for default or predictable credentials  
([OCNSP-NETW-003](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-003)) Test for high availability mechanisms  
([OCNSP-NETW-004](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-004)) Test of low layer protocols protection  
([OCNSP-NETW-005](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-005)) Test for printers hardening  
([OCNSP-NETW-006](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-006)) Test for presence of network segmentation  
([OCNSP-NETW-007](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-007)) Test access control between the segments of the network  
([OCNSP-NETW-008](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-008)) Test for the presence and configuration of a dedicated sysadmin/netadmin subnet  
([OCNSP-NETW-009](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-009)) Test for the presence and configuration of one or more DMZ  
([OCNSP-NETW-010](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-010)) Test for private/public Wifi segmentation with the main network  
([OCNSP-NETW-011](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-011)) Test for the presence and configuration of VoIP networks  
([OCNSP-NETW-012](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-012)) Test for SCADA/ICS segmentation with the main network     
([OCNSP-NETW-013](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-013)) Test for interconnection security with Internet  
([OCNSP-NETW-014](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-014)) Test for interconnection security with remote agencies    
([OCNSP-NETW-015](https://github.com/astar-security/cheat/wiki/OCNSP-NETW-015)) Test for interconnection security with partner networks  

## Protocols

## Infrastructure
([OCNSP-HOST-001](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-001)) Review end point encryption  
([OCNSP-HOST-002](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-002)) Test for BIOS/UEFI modification  
([OCNSP-HOST-003](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-003)) Test for local Administrator reuse  
([OCNSP-HOST-004](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-004)) Test for VoIP end points phones  
([OCNSP-HOST-005](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-005)) Test for OS hardening  
([OCNSP-HOST-006](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-006)) Test known vulnerabilities due to outdated OS  
([OCNSP-HOST-007](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-007)) Test for default or predictable credentials  
([OCNSP-HOST-008](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-008)) Test exploit against Public-Facing equipment  

## Operational Technologies (OT)

## Applications
([OCNSP-APSC-001](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-001)) Check the unicity of service per server  
([OCNSP-APSC-002](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-002)) Check for superfluous programs or services on workstations  
([OCNSP-APSC-003](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-003)) Check for superfluous programs or services on servers  
([OCNSP-APSC-004](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-004)) Look for services based on weak protocols  
([OCNSP-APSC-005](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-005)) Look for encrypted protocol security  
([OCNSP-APSC-006](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-006)) Apply OWASP against Web applications  
([OCNSP-APSC-007](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-007)) Test the Active Directory hardening  
([OCNSP-APSC-008](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-008)) Test the Databases hardening  
([OCNSP-APSC-009](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-009)) Test the Backup server hardening  
([OCNSP-APSC-010](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-010)) Test the Virtual Manager hardening  
([OCNSP-APSC-011](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-011)) Test the VoIP server hardening  
([OCNSP-APSC-012](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-012)) Test known vulnerabilties due to outdated technologies  
([OCNSP-APSC-013](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-013)) Test industrial IT control system (SCADA)  
([OCNSP-APSC-014](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-014)) Test for e-mail server hardening  
([OCNSP-APSC-015](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-015)) Test for DNS server hardening  
([OCNSP-APSC-016](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-016)) Test for default or predictable credentials  
([OCNSP-APSC-017](https://github.com/astar-security/cheat/wiki/OCNSP-APSC-017)) Test for thick clients

## Data security 
([OCNSP-DATA-001](https://github.com/astar-security/cheat/wiki/OCNSP-DATA-001)) Test for anonymous share access  
([OCNSP-DATA-002](https://github.com/astar-security/cheat/wiki/OCNSP-DATA-002)) Ask if sensitive data are stored in Cloud  
([OCNSP-DATA-003](https://github.com/astar-security/cheat/wiki/OCNSP-DATA-003)) Test for overprivileged user on workstations  
([OCNSP-DATA-004](https://github.com/astar-security/cheat/wiki/OCNSP-DATA-004)) Test users' privilege over sensitive shared folders  
([OCNSP-DATA-005](https://github.com/astar-security/cheat/wiki/OCNSP-DATA-005)) Look for sensitive data in common shares  
([OCNSP-DATA-006](https://github.com/astar-security/cheat/wiki/OCNSP-DATA-006)) Test presence of production data in testing environments 

## Access

## Workstations

## Staff awareness   
([OCNSP-AWRN-001](https://github.com/astar-security/cheat/wiki/OCNSP-AWRN-001)) Test for user vigilance over physical entrances  
([OCNSP-AWRN-002](https://github.com/astar-security/cheat/wiki/OCNSP-AWRN-002)) Test for sensitive data leak through unsecured support  
([OCNSP-AWRN-003](https://github.com/astar-security/cheat/wiki/OCNSP-AWRN-003)) Test for unlocked active sessions  
([OCNSP-AWRN-004](https://github.com/astar-security/cheat/wiki/OCNSP-AWRN-004)) Test for vigilance about suspicious activity  
([OCNSP-AWRN-005](https://github.com/astar-security/cheat/wiki/OCNSP-AWRN-005)) Test for users'passwords resistance to bruteforce 

## Reaction capabilities
([OCNSP-REAC-001](https://github.com/astar-security/cheat/wiki/OCNSP-REAC-001)) Audit detection capabilities  
([OCNSP-REAC-002](https://github.com/astar-security/cheat/wiki/OCNSP-REAC-002)) Audit incident response capabilities  
([OCNSP-REAC-003](https://github.com/astar-security/cheat/wiki/OCNSP-REAC-003)) Audit recovery capabilities (backup)  


For any question/support about this project, please visit: [www.astar.org](https://www.astar.org).