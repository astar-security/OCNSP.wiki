# Audit Thick Clients

## Scope
```diff
- Contribution needed
```
## Informations gathering

the "CFF EXPLORER" tool can be used to get information on the nature of the assembly especially the language used. This tool allows you to read the headers, the metadata, the included resources and more.

## Network analysis

the "Microsoft Network monitor" tool can be used in order to find out the servers and ports that the application is communicating with. it captures packet by pid, by this way, you can list all the traffic of the audited software.

![](https://www.arnavsharma.net/uploads/3/4/7/1/34713736/9108764_orig.jpg)

this tool can be used jointly with wireshark or TCPView if you are more accustomed with the displaying of those one.

## Network alteration

BurpSuite can be used if the traffic use HTTP(S) protocol, however, if the software use a multiport and multi server communications with non-http protocols, it won't be the easiest choice.
For those cases 'Echo Mirage' will be handier. it can inject a custom DLL into a process memory, this one is responsable for network low layer access, it will redirect traffic to 'Echo mirage'. This way, it is possible to intercept/alter/log on every inbound or outbound traffic. (like burp would do)

![](http://attackprevention.com/wp-content/uploads/2018/02/Echo-Mirage.png)

## Files and registry being accessed

In order to get an exhaustive view of file system interaction between the software and the OS (including smb remote share)  'Process Monitor' from 'Sysinternals suite' can be used. In fact, this tools is an all in one swiss knife because it also list every TCP interactions and every registry access.
That way, it is possible to control for sensitives informations stored in : 
- configuration files
- log files
- registry
- other file used by the software

![](https://kb.acronis.com/system/files/content/2008/02/2295/aa00079.png)

## Inspecting process memory

'Process Hacker' is used to inspect a process at runtime, it is possible to recover connection string or sensitive information in memory using it. 

![](https://images.sftcdn.net/images/t_app-cover-l,f_auto/p/54adb4a0-96d4-11e6-b721-00163ec9f5fa/4120757847/process-hacker-screenshot.jpg)

## Decompiler and code analysis
```diff
- Contribution needed
```

## Binary alteration
```diff
- Contribution needed
```
## Logging

If the application is logging on a remote server or a share, it may be possible to poison the log sending false data (a minimalist test would be to change the OS date and time on the client in order to poison timestamp of the log) 

## Unsigned code

It is essential for a company to sign their applications to ensure the integrity and reputation of the application. When an application is digitally signed, it ensures that the application cannot be tampered with. To make sure that the assembly is signed by developers. We can use 'Sigcheck.exe' from 'Sysinternals' suite of tools to check this.

## Tools links
- CFF EXPLORER : http://www.ntcore.com/exsuite.php
- Microsoft Network monitor : https://www.microsoft.com/en-us/download/4865
- Echo Mirage
- Process Monitor
- regshot https://sourceforge.net/projects/regshot/
- Process Hacker: https://sourceforge.net/projects/processhacker/
- Sigcheck.exe


