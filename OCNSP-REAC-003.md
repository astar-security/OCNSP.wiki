# Audit recovery capabilities

## Audit backup policy

### Scope
Ask if all the sensitive data location are known  
Ask if all the sensitive data are included in the backup policy  

### Frequency
Ask for the Recovery Point Objective (RPO) and check if the backup frequency is consistent with this objective.  

A standard backup policy should allow to restore:
* one point per day over the last 8 days (incremental or full backup)
* one point per week over the last 4 weeks (full backup)
* one point per month over the last 12 months (full backup)

### Storage
A copy of the backup has to be stored unconnected to prevent malicious tampering (like cryptolocker)    
A copy of the backup has to be stored off-site to prevent natural disaster  
The backups and the copies must be transmitted and stored encrypted  

## Audit restore process and capabilities

### Scope
Having backup of the data is not the end. The IT should be able to : 
* make sure that the restored asset is now healthy and not threatened anymore
* restore backup in an acceptable delay
* measure the data losses due to the gap between the incident and the last backup point
