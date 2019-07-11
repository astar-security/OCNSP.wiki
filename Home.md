# Open Corporate Network Security Project (OCNSP) Testing Guide v0.3

### Defense in Depth approach
The security concept called _defense in depth_ postulates that each abstraction layer of the information system (from human to RJ45) must have its own security measures since none of them, alone, is infallible

## Knowledge: Cartography over the network and its events
([OCNSP-CART-001](https://github.com/astar-security/cheat/wiki/OCNSP-CART-001)) Audit network cartography  
([OCNSP-CART-002](https://github.com/astar-security/cheat/wiki/OCNSP-CART-002)) Audit QoS/QoE capabilities  
([OCNSP-CART-003](https://github.com/astar-security/cheat/wiki/OCNSP-CART-003)) Audit logging capabilities  
([OCNSP-CART-004](https://github.com/astar-security/cheat/wiki/OCNSP-CART-004)) Audit security alert capabilities  
([OCNSP-CART-005](https://github.com/astar-security/cheat/wiki/OCNSP-CART-005)) Audit restore process and capabilities  

## Anticipation: Policies, Procedures & Awareness
([OCNSP-PPAW-001](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-001)) Audit backup policy  
([OCNSP-PPAW-002](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-002)) Audit update policy  
([OCNSP-PPAW-003](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-003)) Audit acceptance policy  
([OCNSP-PPAW-004](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-004)) Audit Incident response process    
([OCNSP-PPAW-005](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-005)) Test for user vigilance over physical entrances  
([OCNSP-PPAW-006](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-006)) Test for sensitive data leak through unsecured support  
([OCNSP-PPAW-007](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-007)) Test for unlocked active sessions  
([OCNSP-PPAW-008](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-008)) Test for vigilance about suspicious activity  
([OCNSP-PPAW-009](https://github.com/astar-security/cheat/wiki/OCNSP-PPAW-009)) Test for users'passwords resistance to bruteforce  

## Physical protection
([OCNSP-PHYS-001](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-001)) Review physical entrances of the buildings  
([OCNSP-PHYS-002](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-002)) Enumerate physical access of Layer 1  
([OCNSP-PHYS-003](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-003)) Test access to server room and patch bay  
([OCNSP-PHYS-004](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-004)) Test access to sensitive assets  
([OCNSP-PHYS-005](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-005)) Test network access through outdoor equipment  
([OCNSP-PHYS-006](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-006)) Test WiFi security  
([OCNSP-PHYS-007](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-007)) Test Network Access Control mechanisms  
([OCNSP-PHYS-008](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-008)) Test for interconnection security with Internet  
([OCNSP-PHYS-009](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-009)) Test for interconnection security with remote agencies    
([OCNSP-PHYS-010](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-010)) Test for interconnection security with partner networks  

## Network security
([OCNSP-MHNT-001](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-001)) Test known vulnerabilties due to outdated firmware  
([OCNSP-MHNT-002](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-002)) Test for default or predictable credentials  
([OCNSP-MHNT-003](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-003)) Test for high availability mechanisms  
([OCNSP-MHNT-004](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-004)) Test of low layer protocols protection  
([OCNSP-MHNT-005](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-005)) Test for printers hardening  
([OCNSP-RANT-001](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-001)) Test for presence of network segmentation  
([OCNSP-RANT-002](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-002)) Test access control between the segments of the network  
([OCNSP-RANT-003](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-003)) Test for the presence and configuration of a dedicated sysadmin/netadmin subnet  
([OCNSP-RANT-004](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-004)) Test for the presence and configuration of one or more DMZ  
([OCNSP-RANT-005](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-005)) Test for private/public Wifi segmentation with the main network  
([OCNSP-RANT-006](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-006)) Test for the presence and configuration of VoIP networks  
([OCNSP-RANT-007](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-007)) Test for SCADA/ICS segmentation with the main network     

## Host security
([OCNSP-HOST-001](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-001)) Review end point support encryption  
([OCNSP-HOST-002](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-002)) Test for BIOS/UEFI modification  
([OCNSP-HOST-003](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-003)) Test for local Administrator reuse  
([OCNSP-HOST-004](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-004)) Test for VoIP end points phones  
([OCNSP-HOST-005](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-005)) Test for OS hardening  
([OCNSP-HOST-006](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-006)) Test known vulnerabilities due to outdated OS  
([OCNSP-HOST-007](https://github.com/astar-security/cheat/wiki/OCNSP-HOST-007)) Test for default or predictable credentials  

## Applications security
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