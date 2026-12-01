## tty_shell ##

python3 -c 'import pty; pty.spawn("/bin/bash")'

python -c 'import pty; pty.spawn("/bin/bash")'

export TERM=xterm

## Port Scan ##

nmap -sS -sV -sC -vv -T5 10.16.64.80 -oN Scane.txt -A

rustscan -a 10.16.64.80 --ulimit 5000 -- -A -sS -sV -sC -oN Scane_result.txt


## Directory Brute-forcing ##

gobuster dir -u http://10.16.64.80 -w /usr/share/wordlists/dirb/common.txt

gobuster dir -u http://example.com -w /usr/share/wordlists/dirb/common.txt -x php,txt,html

dirsearch -u http://example.com -e php,html,js

ffuf -w /usr/share/wordlists/dirb/common.txt -u http://example.com

feroxbuster -u http://example.com -w /usr/share/wordlists/dirb/common.txt

dirb http://example.com /usr/share/wordlists/dirb/common.txt

find / -type d -name "folder_name" 2>/dev/null

ls -d */

locate "folder_name"

dir /AD /S /B

dir /S /P "folder_name"


## Subdomain Enumeration ##

subfinder -d example.com -o subdomains.txt

assetfinder --subs-only example.com > subdomains.txt

amass enum -passive -d example.com -o subdomains.txt

findomain -t example.com -u subdomains.txt

curl -s "https://crt.sh" | jq -r '.[].name_value' | sort -u

gobuster dns -d example.com -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt


## Vulnerability Scanning ##

## 1. Nuclei ##

nuclei -u https://example.com

nuclei -l live_subdomains.txt -o nuclei_results.txt

nuclei -u https://example.com -s critical,high

nuclei -update-templates

## 1. Nmap ##

nmap -sV --script vuln 192.168.1.1

nmap -p 445 --script smb-vuln* 192.168.1.1

nikto -h http://example.com




