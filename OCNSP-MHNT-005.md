# Test for printers hardening

Complete state of the art guideline: https://hacking-printers.net/wiki/index.php/Printer_Security_Testing_Cheat_Sheet (see also the main page)  

## Assessment
One complete tool: https://github.com/RUB-NDS/PRET  

Main commands:
```
mirror       // Mirror remote filesystem to local dir
fuzz path    // Explore fs structure with path traversal strategies      
fuzz blinf   // Read-only tests for existing files like /etc/passwd
df           // Show volume information
```

Useful commands with PJL:
```
python pret.py <IP> pjl
:/> info config
:/> unlock
:/> hold      // to write printed files
```
Useful commands with PS:
```
python pret.py <IP> ps
:/> unlock
:/> capture start
:/> capture list
:/> capture fetch
:/> dicts
:/> dump <DICT_NAME>
```
```