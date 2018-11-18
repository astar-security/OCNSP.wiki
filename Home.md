# Open Corporate Network Security Project (OCNSP) Testing Guide v0.1

### Defense in Depth approach
The security concept called _defence in depth_ postulates that each abstraction layer of the information system (from human to RJ45) must have its own security measures since none of them, alone, is infallible

## Governance and anticipation
([OCNSP-GVAN-001](https://github.com/astar-security/cheat/wiki/OCNSP-GVAN-001)) Test for backup policy  

## Overview and knowledge over the network and its events

## Reduction and protection of Physical network's surface exposure
([OCNSP-PHYS-001](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-001)) Review physical entrances of the buildings  
([OCNSP-PHYS-002](https://github.com/astar-security/cheat/wiki/OCNSP-PHYS-002)) Enumerate physical access of Layer 1  

## Maintenance and hardening over network equipment

## Reduction of access in the network to the strict necessary
([OCNSP-RANT-001](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-001)) Test for network segmentation  
([OCNSP-RANT-002](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-002)) Test access between the segments of the network  
([OCNSP-RANT-003](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-003)) Test for the presence and configuration of a dedicated sysadmin/netadmin segment  
([OCNSP-RANT-004](https://github.com/astar-security/cheat/wiki/OCNSP-RANT-004)) Test for the presence and configuration of one or more DMZ  

## Maintenance and hardening over hardware and systems
([OCNSP-MHHS-001](https://github.com/astar-security/cheat/wiki/OCNSS-EPH-001)) Review end point support encryption  
([OCNSP-MHHS-002](https://github.com/astar-security/cheat/wiki/OCNSS-EPH-002)) Test for BIOS/UEFI modification  
([OCNSP-MHHS-003](https://github.com/astar-security/cheat/wiki/OCNSS-EPH-003)) Test for local Administrator reuse  
([OCNSP-MHHS-004](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-004)) Test for VoIP end points phones  
([OCNSP-MHHS-005](https://github.com/astar-security/cheat/wiki/OCNSP-MHHS-005)) Test for OS hardening  


## Reduction of applications and services to the strict necessary

## Maintenance and hardening over applications and services
([OCNSP-MHAS-001](https://github.com/astar-security/cheat/wiki/OCNSS-PROT-001)) Look for clear text listening services  
([OCNSP-MHAS-002](https://github.com/astar-security/cheat/wiki/OCNSS-PROT-002)) Look for clear text communications  
([OCNSP-MHAS-003](https://github.com/astar-security/cheat/wiki/OCNSP-MHAS-003)) Apply OWASP against Web applications

## Reduction of permissions and access to the strict necessary 
([OCNSP-PERM-001](https://github.com/astar-security/cheat/wiki/OCNSS-PERM-001)) Test for anonymous share access
([OCNSP-PERM-002](https://github.com/astar-security/cheat/wiki/OCNSS-PERM-002)) Ask if sensitive data are stored in Cloud


## User's awareness
([OCNSP-UAWR-001](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-001)) Test for user vigilance over physical entrances  
([OCNSP-UAWR-002](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-002)) Test for sensitive data leak through unsecured support  
([OCNSP-UAWR-003](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-003)) Test for unlocked active sessions  
([OCNSP-UAWR-004](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-004)) Test for vigilance about suspicious activity
([OCNSP-UAWR-005](https://github.com/astar-security/cheat/wiki/OCNSP-UAWR-005)) Test for users'passwords resistance to bruteforce

## Incident response capabilities
  
  
  
Still better than us:  
https://www.owasp.org/index.php/Penetration_testing_methodologies

![](https://imgs.xkcd.com/comics/standards.png)

