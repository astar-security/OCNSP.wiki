# Test the Backup server hardening

## Scope
Backup servers hold very sensitive data (like a VM snapshot of the Domain controller for example).  
Especially when data are saved on NAS or other COTS, the hardening is not straightforward and not similar to Windows hardening.  

Usual flaws are:
- SMB/NFS unprotected shares which expose backuped data
- Directory traversal on the Web interface
- Predictable credentials
- Useless and unsecured access protocols (telnet, ...)

