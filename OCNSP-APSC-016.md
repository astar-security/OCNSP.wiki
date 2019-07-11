# Test for default or predictable credentials

## Scope
- SNMP
- OpenSSH
- MySQL
- PostgreSQL
- SQL Server
- ...

## Assessment
### SNMP
```
snmpcheck -t <@ip> -c public -v <version>
```
Ou:
```  
snmpwalk -v 1 -c <COMMUNITY> <IP>
snmpwalk -v 2c -c <COMMUNITY> <IP>
snmpwalk -v 3 -u readonly  <IP>
snmpwalk -v 3 -l noAuthNoPriv -u <USER> -c <COMMUNITY> <IP> 
snmpwalk -v 3 -l authNoPriv -u <USER> -a <AUTH_PROT> -A <AUTH_PASS>  <IP>
snmpwalk -v 3 -l authPriv -u <USER> -c <COMMUNITY> -a <AUTH_PROT> -A <AUTH_PASS> -x <PRIVACY_PROT> -X <PRIVACY_PASS>  <IP>
```
Ecrire:
```
snmpset -v 1 -c <COMMUNITY> <IP> system.sysContact.0 s <ARBITRARY_STRING>
```

### FTP
```
hydra -s 21 -L Bruteforce/brutespray/wordlist/ftp/user -P /Bruteforce/brutespray/wordlist/ftp/password ftp://10.11.1.8
```