# Test for DNS server hardening

## Assessment
### Zone transfer
Check if the DNS servers allow DNS zone transfer:
```
dig @<SERVERIP> axfr <DNS_NAME>
```

### Unsecure update
Check if the DNS servers allow DNS unsecure update:  
From Windows Server:
```
dnscmd.exe <DNS_SERVER> /ZoneInfo <DNS_NAME> AllowUpdate
```
## Loot and discovery
