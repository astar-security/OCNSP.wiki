# Open Corporate Network Security Project (OCNSP) Testing Guide v0.2

### Defense in Depth approach
The security concept called _defense in depth_ postulates that each abstraction layer of the information system (from human to RJ45) must have its own security measures since none of them, alone, is infallible

## Governance and anticipation
([OCNSP-GVAN-001](https://github.com/astar-security/cheat/wiki/OCNSP-GVAN-001)) Audit backup policy  
([OCNSP-GVAN-002](https://github.com/astar-security/cheat/wiki/OCNSP-GVAN-002)) Audit update policy  
([OCNSP-GVAN-003](https://github.com/astar-security/cheat/wiki/OCNSP-GVAN-003)) Audit acceptance policy  

## Overview and knowledge over the network and its events
([OCNSP-OKNE-001](https://github.com/astar-security/cheat/wiki/OCNSP-OKNE-001)) Audit network cartography  
([OCNSP-OKNE-002](https://github.com/astar-security/cheat/wiki/OCNSP-OKNE-002)) Audit QoS/QoE capabilities  
([OCNSP-OKNE-003](https://github.com/astar-security/cheat/wiki/OCNSP-OKNE-003)) Audit logging capabilities  

## Reduction and protection of Physical network's surface exposure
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

## Maintenance and hardening over network equipment
([OCNSP-MHNT-001](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-001)) Test known vulnerabilties due to outdated firmware  
([OCNSP-MHNT-002](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-002)) Test for default or predictable credentials  
([OCNSP-MHNT-003](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-003)) Test for high availability mechanisms  
([OCNSP-MHNT-004](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-004)) Test of low layer protocols protection  
([OCNSP-MHNT-005](https://github.com/astar-security/cheat/wiki/OCNSP-MHNT-005)) Test for printers hardening  

## Reduction of access in the network to the strict necessary
([OCNSP-RANT-001](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-001)) Test for presence of network segmentation  
([OCNSP-RANT-002](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-002)) Test access control between the segments of the network  
([OCNSP-RANT-003](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-003)) Test for the presence and configuration of a dedicated sysadmin/netadmin subnet  
([OCNSP-RANT-004](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-004)) Test for the presence and configuration of one or more DMZ  
([OCNSP-RANT-005](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-005)) Test for private/public Wifi segmentation with the main network  
([OCNSP-RANT-006](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-006)) Test for the presence and configuration of VoIP networks  
([OCNSP-RANT-007](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-007)) Test for SCADA/ICS segmentation with the main network     

## Maintenance and hardening over hardware and systems
([OCNSP-MHHS-001](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-001)) Review end point support encryption  
([OCNSP-MHHS-002](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-002)) Test for BIOS/UEFI modification  
([OCNSP-MHHS-003](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-003)) Test for local Administrator reuse  
([OCNSP-MHHS-004](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-004)) Test for VoIP end points phones  
([OCNSP-MHHS-005](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-005)) Test for OS hardening  
([OCNSP-MHHS-006](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-006)) Test known vulnerabilities due to outdated OS  
([OCNSP-MHHS-007](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-007)) Test for default or predictable credentials  

## Reduction of applications and services to the strict necessary
([OCNSP-RMAS-001](https://github.com/astar-security/cheat/wiki/OCNSP-RMAS-001)) Check the unicity of service per server  
([OCNSP-RMAS-002](https://github.com/astar-security/cheat/wiki/OCNSP-RMAS-002)) Check for superfluous programs or services on workstations  
([OCNSP-RMAS-003](https://github.com/astar-security/cheat/wiki/OCNSP-RMAS-003)) Check for superfluous programs or services on servers  

## Maintenance and hardening over applications and services
([OCNSP-MHAS-001](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-001)) Look for services based on weak protocols  
([OCNSP-MHAS-002](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-002)) Look for encrypted protocol security  
([OCNSP-MHAS-003](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-003)) Apply OWASP against Web applications  
([OCNSP-MHAS-004](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-004)) Test the Active Directory hardening  
([OCNSP-MHAS-005](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-005)) Test the Databases hardening  
([OCNSP-MHAS-006](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-006)) Test the Backup server hardening  
([OCNSP-MHAS-007](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-007)) Test the Virtual Manager hardening  
([OCNSP-MHAS-008](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-008)) Test the VoIP server hardening  
([OCNSP-MHAS-009](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-009)) Test known vulnerabilties due to outdated technologies  
([OCNSP-MHAS-010](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-010)) Test industrial IT control system (SCADA)  
([OCNSP-MHAS-011](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-011)) Test for e-mail server hardening  
([OCNSP-MHAS-012](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-012)) Test for DNS server hardening  
([OCNSP-MHAS-013](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-013)) Test for default or predictable credentials  
([OCNSP-MHAS-014](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-014)) Test for thick clients


## Reduction of permissions/access to the strict necessary 
([OCNSP-PERM-001](https://github.com/astar-security/cheat/wiki/OCNSP-PERM-001)) Test for anonymous share access  
([OCNSP-PERM-002](https://github.com/astar-security/cheat/wiki/OCNSP-PERM-002)) Ask if sensitive data are stored in Cloud  
([OCNSP-PERM-003](https://github.com/astar-security/cheat/wiki/OCNSP-PERM-003)) Test for overprivileged user on workstations  
([OCNSP-PERM-004](https://github.com/astar-security/cheat/wiki/OCNSP-PERM-004)) Test users' privilege over sensitive shared folder  


## User's awareness
([OCNSP-UAWR-001](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-001)) Test for user vigilance over physical entrances  
([OCNSP-UAWR-002](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-002)) Test for sensitive data leak through unsecured support  
([OCNSP-UAWR-003](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-003)) Test for unlocked active sessions  
([OCNSP-UAWR-004](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-004)) Test for vigilance about suspicious activity  
([OCNSP-UAWR-005](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-005)) Test for users'passwords resistance to bruteforce

## Incident response capabilities
([OCNSP-IRCP-001](https://github.com/astar-security/cheat/wiki/OCNSP-IRCP-001)) Audit security alert capabilities  
([OCNSP-IRCP-002](https://github.com/astar-security/cheat/wiki/OCNSP-IRCP-002)) Audit Incident response process    
([OCNSP-IRCP-003](https://github.com/astar-security/cheat/wiki/OCNSP-IRCP-003)) Audit restore process and capabilities  