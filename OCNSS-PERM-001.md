# Test for anonymous share access

## NFS
List NFS shares and permissions with:
```
nmap -Pn -sV --script=nfs-showmount --script=nfs-ls -n -vv -p 111 -oA nmap_nfs <TARGET_CIDR>
```

## SMB
List SMB shares and permissions with:
```
nmap -Pn -sV -sSU --script=smb-enum-shares -n -vv -p U:137,T:139,445 -oA nmap_smb <TARGET_CIDR>
```
Quick grep: `grep -B 2 "Anonymous access: READ" nmap_smb.nmap`