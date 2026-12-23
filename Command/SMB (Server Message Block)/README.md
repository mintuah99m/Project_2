  # 📋 1. SMB Scanning and Enumeration with Nmap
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


# 🎯 2. Share List and Access (smbclient)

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
### 2.6 Commands within the smbclient shell:
```bash
• ls — list files and folders
• cd <folder> — change directory
• get <filename> — download a file
• put <filename> — upload a file
• mget * (with recurse ON and prompt OFF) — download all files at once
```

# 🔍3. Checking Permissions and Locating Files (smbmap)
`smbmap is highly effective for getting a quick overview of which shares have READ or WRITE permissions.`
### 3.1 Null Session Check
```bash
smbmap -H <TARGET_IP>
```
### 3.2 Check using a guest user
```bash
smbmap -H <TARGET_IP> -u guest
```
### 3.3 Check using a specific username and password
```bash
smbmap -H <TARGET_IP> -u <USERNAME> -p <PASSWORD>
```
### 3.4 List all files within the share recursively
```bash
smbmap -H <TARGET_IP> -u <USERNAME> -p <PASSWORD> -R
```
























