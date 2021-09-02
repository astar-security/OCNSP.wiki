# Review end point encryption

Assert that end point supports are well encrypted.  

## Scope
This include:
* Hard drive for workstation, laptop, ...
* External hard drive, usb key, SD cards, ...
* Roaming assets: smartphones, sales laptops, ...

Encryption should cover the entire Operating System and the data.

## Assessment
### Linux
```diff
- Contribution needed
```
### Windows
Mount Windows hard drive from a Live OS or with a external hard drive plug.  
In modern distributions, the OS is not actually closed at shutdown and the hard drive can refuse to be mounted. Workaround consists to perform fsck on this hard drive:  
```diff
- Contribution needed
```
Wide verification can be made over a domain using Pingcastle : 
``` 
.\PingCastle.exe --user <USER> --password '<PASSWORD>' --server <DC_IP> --scanner laps_bitlocker
```

### Mac OS
```diff
- Contribution needed
```
### iOS
```diff
- Contribution needed
```
### Android
```diff
- Contribution needed
```

## Loot and pivoting
### Windows
* Gather local and domain cached hashes with secretsdump or creddump7 (https://github.com/Neohapsis/creddump7):
```
# secretsdump : the best
impacket-secretsdump -sam SAM -security SECURITY -system SYSTEM LOCAL

# ./pwdump.py (for local hashes)
usage: ./pwdump.py <system hive> <SAM hive>

# ./lsadump.py (for dumping lsa secret)
usage: ./lsadump.py <system hive> <security hive> <true(vista/7)/false(XP)>

# ./cachedump.py (for domain cached hashes)
usage: ./cachedump.py <system hive> <security hive> <true(vista/7)/false(XP)>
```
  * Reuse local hashes through PTH technique with `psexec`, `crackmapexec`, ...   
  * Break the domain cached hashes with `john` or `hashcat`:
```
# john --format=mscash2 --wordlist=/usr/share/wordlists/rockyou.txt hashes
```
* Modify SAM with `chntpw` to create new admin user or modify existing ones (enable, disable, blank password)  
* Extract browser entire profile and reinject it in another instance under your control to browse as the victim (with its cookies, passwords, ...)  
https://support.mozilla.org/en-US/kb/back-and-restore-information-firefox-profiles  
https://hellboundbloggers.com/backup-restore-google-chrome-profile/50609/  
* Extract saved Wifi passphrase and passwords through lazagne-forensic
```
laZagneForensic.py all -local /mnt
```


## Criticality
Considering a reasonable occurrence of one lost/theft every two years for medium sized enterprises, non encrypted devices criticality is defined as:
* Critical for roaming devices
* High for local devices in a sensitive network (banking, defense, ...)
* Medium for local devices in an usual network

## Fix
```diff
- Contribution needed
```

## Resources
```diff
- Contribution needed
```
