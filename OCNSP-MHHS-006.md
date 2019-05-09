# Test known vulnerabilities due to outdated OS  

## Scope
* Lack of security patch
* Patch installed but not activated
* Unsupported OS

## Assessment

### OS familiy
OS family can be fingerprinted based on the TCP/IP stack implementation.  
The following observation are commonly true:  
* Windows: ttl: 128
* Linux: ttl: 64
* BSD: ttl 256

### Linux/BSD family
OS can also be fingerprinted according to the exposed services when they are packaged.  
The websites pkgs.org allows to know the version of each package for Linux distribution.  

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
* IIS 5.0: TLS 1.0 - SSL 3.0 - SSL 2.0 (Cipher support RC4, RC2, EXP-RC4, EXP-RC2, DES, 3DES)
* IIS 6.0: TLS 1.0 - SSL 3.0 - SSL 2.0 
* IIS 7.0: TLS 1.0 - SSL 3.0 - SSL 2.0 
* IIS 7.5: TLS 1.0 - SSL 3.0 - SSL 2.0
* IIS 8.0: TLS 1.2 - TLS 1.1 - TLS 1.0 - SSL 3.0
* IIS 8.5: TLS 1.2 - TLS 1.1 - TLS 1.0 - SSL 3.0
* IIS 10.0: TLS 1.2 - TLS 1.1 - TLS 1.0