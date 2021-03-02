# Test for users'passwords resistance to bruteforce

## Scope
Tests users'passwords on:
- Windows Domain
- Web applications
- ...

## Extraction

### From the user list
You have to perform an online bruteforce against the DC.  
Make sure the password policy does not lock account after several login fails.  
``` diff
- Contribution needed
```

### From meterpreter session on DC
Use `hashdump` or `smart_hashdump`

### From NTDS.dit
NTDS.dit is a file designed to domain controller replication. It contains all the internal configuration and can be parsed.  
To create this file you need an administrator/SYSTEM access to domaine controller and a powershell:
```
C:\>ntdsutil
ntdsutil: activate instance ntds
ntdsutil: ifm
ifm: create full c:\pentest
ifm: quit
ntdsutil: quit
``` 
Then copy the ntds.dit file on your linux system and run:
```
impacket-secretsdump -system <PATH_TO_SYSTEM_FILE> -ntds <PATH_TO_ntds.dit_FILE> LOCAL > hashes
```
Another way:
```
esedbexport -m tables <PATH_TO_NTDS.dit>
python dsusers.py ~/ntds.export/datatable.3  ~/ntds.export/link_table.4 ~/TEMP  --passwordhashes --passwordhistory --lmoutfile LM.out --ntoutfile NT.out --pwdformat john --syshive ~/SYSTEM
```
`31d6cfe0d16ae931b73c59d7e0c089c0` is a blank NT hash.  
`aad3b435b51404eeaad3b435b51404ee` is a blank LM hash.

## Assessment
### john the ripper
```
john --format=nt --fork=8 (--wordlist=<WORDLIST>) <HASHES_FILE>
john --format=lm --fork=8 (--wordlist=<WORDLIST>) <HASHES_FILE>
```