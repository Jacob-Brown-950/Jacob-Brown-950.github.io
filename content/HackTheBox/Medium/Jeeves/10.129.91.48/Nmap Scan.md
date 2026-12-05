---
publish: true
created: 2026-12-03T01:47:44.988Z
modified: 2026-12-05T01:39:25.656Z
---

Initial nmap Scan Data
```
sudo nmap -sC -sV -Pn -oA nmap_scan 10.129.91.48
```

Nmap result:
```
PORT      STATE SERVICE      VERSION  
80/tcp    open  http         Microsoft IIS httpd 10.0  
|_http-title: Ask Jeeves  
|_http-server-header: Microsoft-IIS/10.0  
| http-methods:    
|_  Potentially risky methods: TRACE  
135/tcp   open  msrpc        Microsoft Windows RPC  
445/tcp   open  microsoft-ds Microsoft Windows 7 - 10 microsoft-ds (workgroup: WORKGROUP)  
50000/tcp open  http         Jetty 9.4.z-SNAPSHOT  
|_http-title: Error 404 Not Found  
|_http-server-header: Jetty(9.4.z-SNAPSHOT)  
Service Info: Host: JEEVES; OS: Windows; CPE: cpe:/o:microsoft:windows  
  
Host script results:  
|_clock-skew: mean: 4h59m23s, deviation: 0s, median: 4h59m23s  
| smb2-security-mode:    
|   3.1.1:    
|_    Message signing enabled but not required  
| smb-security-mode:    
|   account_used: guest  
|   authentication_level: user  
|   challenge_response: supported  
|_  message_signing: disabled (dangerous, but default)  
| smb2-time:    
|   date: 2026-12-03T06:15:21  
|_  start_date: 2026-12-03T06:05:27
```