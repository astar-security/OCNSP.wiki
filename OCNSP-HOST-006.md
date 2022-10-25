# Test known vulnerabilities due to outdated OS  

## Scope
* Lack of security patch
* Patch installed but not activated
* Unsupported OS

## Assessment

https://endoflife.date/

### OS familiy
OS family can be fingerprinted based on the TCP/IP stack implementation.  
The following observation are commonly true:  
* Windows: ttl: 128 - id: incremental - winsize: (8192/IIS-7.0->8.5 65392/IIS-10.0)
* Linux: ttl: 64 - winsize: (14600/29600)
* BSD: ttl: 64 - winsize: (65535/FreeBSD-Junos 16384/OpenBSD)
* Cisco: ttl: 256 - winsize: 4128
  
SSL/TLS self-signed certificates can also help to recognize appliance like Cisco, Stormshield, Juniper, ...

### Linux/BSD family
OS can also be fingerprinted according to the exposed services when they are packaged.  
The websites [pkgs.org](https://pkgs.org) allows to know the version of each package for Linux distribution.  
Some examples:
* Debian 7: httpd 2.2.22, OpenSSH 6.6p1, Tomcat 6.0.45/7.0.28/7.0.56/
* Debian 8: httpd 2.4.10, OpenSSH 6.7p1, Tomcat 7.0.56/8.0.14, MySQL 5.7.30
* Debian 9: httpd 2.4.25, OpenSSH 7.4p1, Tomcat 8.5.14
* Debian 10: httpd 2.4.38, OpenSSH 7.9p1, Tomcat 9.0.16
* Ubuntu 12.04: httpd 2.2.22, OpenSSH 5.9p1,, Tomcat 6.0.35/7.0.26
* Ubuntu 14.04 LTS: httpd 2.4.7, OpenSSH 6.6p1, Tomcat 6.0.39/7.0.52
* Ubuntu 16.04 LTS: httpd 2.4.18, OpenSSH 7.2p1, Tomcat 7.0.68/8.0.32
* Ubuntu 18.04 LTS: httpd 2.4.29, OpenSSH 7.6p1, Tomcat 8.5.30/9.0.16
* CentOS/RHEL 5: httpd 2.2.3, OpenSSH 4.3
* CentOS/RHEL 6: httpd 2.2.15, OpenSSH 5.3p1, Tomcat 6.0.24
* CentOS/RHEL 7: httpd 2.4.6, OpenSSH 7.4p1, Tomcat 7.0.76

### Windows family
The Windows version can be deduced from the IIS version installed: 
* IIS 5.0: Windows 2000
* IIS 6.0: Windows Server 2003 	
* IIS 7.0: Windows Server 2008 and Windows Vista 	
* IIS 7.5: Windows Server 2008 R2 and Windows 7 	
* IIS 8.0: Windows Server 2012 and Windows 8 	
* IIS 8.5: Windows Server 2012 R2 and Windows 8.1 	
* IIS 10.0: Windows Server 2016 and Windows 10
  
When the version of IIS is not disclosed, sometimes it can be deduced from the SSL/TLS support (if the default setting are not customized):
* IIS 5.0: TLS 1.0 - SSL 3.0 - SSL 2.0 (support RC4, RC2, EXP-RC4, EXP-RC2, DES)
* IIS 6.0: TLS 1.0 - SSL 3.0 - SSL 2.0 
* IIS 7.0: TLS 1.0 - SSL 3.0 - SSL 2.0 
* IIS 7.5: TLS 1.0 - SSL 3.0 - SSL 2.0
* IIS 8.0: TLS 1.2 - TLS 1.1 - TLS 1.0 - SSL 3.0
* IIS 8.5: TLS 1.2 - TLS 1.1 - TLS 1.0 - SSL 3.0
* IIS 10.0: TLS 1.2 - TLS 1.1 - TLS 1.0

## Exploit
The vulnerabilities can be deduced from the fingerprinted version through vulners.com:  
```
#Find the CVE related to a specific CPE:
https://vulners.com/api/v3/search/lucene?query=type:cve%20AND%20cpe:%22cpe:/a:nginx:nginx:0.6.12%22

#Find the Linux distribution bulletin to know if a packaged version in affected by a given CVE:
https://vulners.com/api/v3/search/lucene?query=type:ubuntu%20AND%20cvelist:%22CVE-2017-9798%22

#Find the exploit available for a given CVE:
https://vulners.com/api/v3/search/lucene?query=cvelist:%22CVE-2016-1551%22%20AND%20bulletinFamily:exploit&size=10
```

[Vulmon](https://github.com/vulmon/Vulmap) permits similar use cases.

[Windows Exploit Suggester](https://github.com/bitsadmin/wesng) can be launched on a target to find available exploits.

### Common powerful exploits
- Bad Neighbor
- Zerologon
- Bluekeep
- SMBGhost
- EternalRomance
- NetAPI
- F5 Big-IP : https://github.com/yasserjanah/CVE-2020-5902
- IBM WebSphere: https://www.zerodayinitiative.com/blog/2020/7/20/abusing-java-remote-protocols-in-ibm-websphere
- SharePoint : https://www.zerodayinitiative.com/blog/2020/6/16/cve-2020-1181-sharepoint-remote-code-execution-through-web-parts