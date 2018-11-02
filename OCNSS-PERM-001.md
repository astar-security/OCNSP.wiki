# Test for anonymous share access

## Assessment
### NFS
List NFS shares and permissions with:
```
nmap -Pn -sV --script=nfs-showmount --script=nfs-ls -n -vv -p 111 -oA nmap_nfs <TARGET_CIDR>
```

### SMB
List SMB shares and permissions with:
```
nmap -Pn -sV -sSU --script=smb-enum-shares -n -vv -p U:137,T:139,445 -oA nmap_smb <TARGET_CIDR>
```
Quick grep: `grep -B 2 "Anonymous access: READ" nmap_smb.nmap`

## Loot and pivoting
Interactively browse SMB share and look for interesting files:
```
### list shares
smbclient -L 121.1.20.161 -W <DOMAIN_NAME> -U <USERNAME>     
Enter DOMAIN\user's password: ******

	Sharename       Type      Comment
	---------       ----      -------
	ADMIN$          Disk      Administration à distance
	C$              Disk      Partage par défaut
	D$              Disk      Partage par défaut
	F$              Disk      Partage par défaut
	G$              Disk      Partage par défaut
	IPC$            IPC       IPC distant

### connect to share
$ smbclient \\\\<IP>\\ADMIN$ -W <DOMAIN_NAME> -U <USERNAME>
```
Use `help` to view the available commands. `more`, `get` and `put` are useful to see, download and upload.