  ### 📋 1. SMB Scanning and Enumeration with Nmap
`To check whether SMB ports (139 and 445) are open on the target machine and to identify any vulnerabilities:`

### 1.1 Run all SMB enumeration scripts
```bash
nmap -p 139,445 --script "smb-enum*" <TARGET_IP>
```

  ### 1.2 SMB Version and OS Detection
```bash
nmap -p 139,445 --script smb-os-discovery <TARGET_IP>
```
### 1.3 Checking for all SMB vulnerabilities (EternalBlue/MS17-010)
```bash
nmap -p 139,445 --script "smb-vuln*" <TARGET_IP>
```


### 🎯 2. Share List and Access (smbclient)

### 2.1 Viewing the share list without a password (Null Session)
```bash
smbclient -L //<TARGET_IP>/ -N
```
### 2.2 View the share list using a username and password
```bash
smbclient -L //<TARGET_IP>/ -U <USERNAME>
```
### 2.3 Connecting to a specific share (Anonymous)
```bash
smbclient //<TARGET_IP>/<SHARE_NAME> -N
```
### 2.4 Connected (Authenticated) to a specific share
```bash
smbclient //<TARGET_IP>/<SHARE_NAME> -U <USERNAME>
```
### 2.5 Forcing a connection using the legacy SMBv1 protocol
```bash
smbclient -N //<TARGET_IP>/<SHARE_NAME> --option="client min protocol"=LANMAN1
```







