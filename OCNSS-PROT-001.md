#  Look for clear text listening services

## Assessment
Use network scanner to discover unsecured protocol like:
* simple HTTP without TLS and without redirection to 443
* telnet, rsh, rlogin instead of SSH
* SNMP (version 1 and 2 send credential in cleartext, version 3 is less unsecure, but not perfect)
* POP3, IMAP, SMTP (instead of POPS, IMAPS, SMTPS)
* Netbios (instead of DNS)