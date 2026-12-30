---
publish: true
created: 2026-12-30T23:35:50.311Z
modified: 2026-12-30T23:40:43.082Z
---

Initial Nmap Scan:
```
sudo nmap -sC -sV -Pn -oA nmap_scan 10.129.231.105
```

Nmap result:
```
PORT     STATE SERVICE       VERSION  
53/tcp   open  domain        Simple DNS Plus  
80/tcp   open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)  
|_http-title: Not Found  
|_http-server-header: Microsoft-HTTPAPI/2.0  
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-12-30 23:33:38Z)  
135/tcp  open  msrpc         Microsoft Windows RPC  
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn  
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: ghost.htb, Site: Default-First-Site-Name)  
| ssl-cert: Subject: commonName=DC01.ghost.htb  
| Subject Alternative Name: DNS:DC01.ghost.htb, DNS:ghost.htb  
| Not valid before: 2024-06-19T15:45:56  
|_Not valid after:  2124-06-19T15:55:55  
|_ssl-date: TLS randomness does not represent time  
443/tcp  open  https?  
445/tcp  open  microsoft-ds?  
464/tcp  open  kpasswd5?  
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0  
636/tcp  open  ssl/ldap      Microsoft Windows Active Directory LDAP (Domain: ghost.htb, Site: Default-First-Site-Name)  
| ssl-cert: Subject: commonName=DC01.ghost.htb  
| Subject Alternative Name: DNS:DC01.ghost.htb, DNS:ghost.htb  
| Not valid before: 2024-06-19T15:45:56  
|_Not valid after:  2124-06-19T15:55:55  
|_ssl-date: TLS randomness does not represent time  
1433/tcp open  ms-sql-s      Microsoft SQL Server 2022 16.00.1000.00; RTM  
| ssl-cert: Subject: commonName=SSL_Self_Signed_Fallback  
| Not valid before: 2026-12-30T23:19:10  
|_Not valid after:  2056-12-30T23:19:10  
|_ssl-date: 2026-12-30T23:34:40+00:00; +3s from scanner time.  
| ms-sql-info:    
|   10.129.231.105:1433:    
|     Version:    
|       name: Microsoft SQL Server 2022 RTM  
|       number: 16.00.1000.00  
|       Product: Microsoft SQL Server 2022  
|       Service pack level: RTM  
|       Post-SP patches applied: false  
|_    TCP port: 1433  
| ms-sql-ntlm-info:    
|   10.129.231.105:1433:    
|     Target_Name: GHOST  
|     NetBIOS_Domain_Name: GHOST  
|     NetBIOS_Computer_Name: DC01  
|     DNS_Domain_Name: ghost.htb  
|     DNS_Computer_Name: DC01.ghost.htb  
|     DNS_Tree_Name: ghost.htb  
|_    Product_Version: 10.0.20348  
2179/tcp open  vmrdp?  
3268/tcp open  ldap          Microsoft Windows Active Directory LDAP (Domain: ghost.htb, Site: Default-First-Site-Name)  
| ssl-cert: Subject: commonName=DC01.ghost.htb  
| Subject Alternative Name: DNS:DC01.ghost.htb, DNS:ghost.htb  
| Not valid before: 2024-06-19T15:45:56  
|_Not valid after:  2124-06-19T15:55:55  
|_ssl-date: TLS randomness does not represent time  
3269/tcp open  ssl/ldap      Microsoft Windows Active Directory LDAP (Domain: ghost.htb, Site: Default-First-Site-Name)  
| ssl-cert: Subject: commonName=DC01.ghost.htb  
| Subject Alternative Name: DNS:DC01.ghost.htb, DNS:ghost.htb  
| Not valid before: 2024-06-19T15:45:56  
|_Not valid after:  2124-06-19T15:55:55  
|_ssl-date: TLS randomness does not represent time  
3389/tcp open  ms-wbt-server Microsoft Terminal Services  
|_ssl-date: 2026-12-30T23:34:40+00:00; +3s from scanner time.  
| ssl-cert: Subject: commonName=DC01.ghost.htb  
| Not valid before: 2026-12-29T23:16:24  
|_Not valid after:  2027-06-30T23:16:24  
| rdp-ntlm-info:    
|   Target_Name: GHOST  
|   NetBIOS_Domain_Name: GHOST  
|   NetBIOS_Computer_Name: DC01  
|   DNS_Domain_Name: ghost.htb  
|   DNS_Computer_Name: DC01.ghost.htb  
|   DNS_Tree_Name: ghost.htb  
|   Product_Version: 10.0.20348  
|_  System_Time: 2026-12-30T23:34:20+00:00  
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)  
|_http-server-header: Microsoft-HTTPAPI/2.0  
|_http-title: Not Found  
8008/tcp open  http          nginx 1.18.0 (Ubuntu)  
|_http-title: Ghost  
| http-robots.txt: 5 disallowed entries    
|_/ghost/ /p/ /email/ /r/ /webmentions/receive/  
|_http-server-header: nginx/1.18.0 (Ubuntu)  
|_http-generator: Ghost 5.78  
8443/tcp open  ssl/http      nginx 1.18.0 (Ubuntu)  
| ssl-cert: Subject: commonName=core.ghost.htb  
| Subject Alternative Name: DNS:core.ghost.htb  
| Not valid before: 2024-06-18T15:14:02  
|_Not valid after:  2124-05-25T15:14:02  
| tls-nextprotoneg:    
|_  http/1.1  
|_http-server-header: nginx/1.18.0 (Ubuntu)  
|_http-title: Did not follow redirect to /login  
|_ssl-date: TLS randomness does not represent time  
| tls-alpn:    
|_  http/1.1  
Service Info: Host: DC01; OSs: Windows, Linux; CPE: cpe:/o:microsoft:windows, cpe:/o:linux:linux_kernel
```