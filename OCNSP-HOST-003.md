# Test for local Administrator reuse

```
crackmapexec smb -u Administrateur -H <HASH_NT> --local-auth <IP>
```

Check if LAPS is installed:
```
.\PingCastle.exe --user <USER> --password '<PASSWORD>' --server <DC_IP> --scanner laps_bitlocker
```