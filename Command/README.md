## tty_shell ##

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```
```bash
python -c 'import pty; pty.spawn("/bin/bash")'
```
```bash
export TERM=xterm
```
## Port Scan ##

```bash
nmap -sS -sV -sC -vv -T5 10.16.64.80 -oN Scane.txt -A
```
```bash
rustscan -a 10.16.64.80 --ulimit 5000 -- -A -sS -sV -sC -oN Scane_result.txt
```


## Directory Brute-forcing ##

## 1. Gobuster ##

```bash
gobuster dir -u http://10.16.64.80 -w /usr/share/wordlists/dirb/common.txt
```
```bash
gobuster dir -u http://example.com -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
```

## 2. Dirsearch ##

```bash
dirsearch -u http://example.com -e php,html,js
```
## 3. Fuff (Fuzz Faster U Fool) ##

```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://example.com
```

## 4. Feroxbuster ##

```bash
feroxbuster -u http://example.com -w /usr/share/wordlists/dirb/common.txt
```

## 5. Dirb ##

```bash
dirb http://example.com /usr/share/wordlists/dirb/common.txt
```

## 6. Linux ##

```bash
find / -type d -name "folder_name" 2>/dev/null
```
```bash
ls -d */
```
```bash
locate "folder_name"
```

## 7. Windows CMD ##

```bash
dir /AD /S /B
```
```bash
dir /S /P "folder_name"
```


## Subdomain Enumeration ##

```bash
subfinder -d example.com -o subdomains.txt
```
```bash
assetfinder --subs-only example.com > subdomains.txt
```
```bash
amass enum -passive -d example.com -o subdomains.txt
```
```bash
findomain -t example.com -u subdomains.txt
```
```bash
curl -s "https://crt.sh" | jq -r '.[].name_value' | sort -u
```
```bash
gobuster dns -d example.com -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```


## Vulnerability Scanning ##

## 1. Nuclei ##

```bash
nuclei -u https://example.com
```
```bash
nuclei -l live_subdomains.txt -o nuclei_results.txt
```
```bash
nuclei -u https://example.com -s critical,high
```
```bash
nuclei -update-templates
```

## 2. Nmap ##

```bash
nmap -sV --script vuln 192.168.1.1
```
```bash
nmap -p 445 --script smb-vuln* 192.168.1.1
```


## 3. Nikto ##

```bash
nikto -h http://example.com
```

## 4. WPScan (WordPress) ##

```bash
wpscan --url https://example.com --enumerate p,t,u
```

## 5. SQLMap (SQL Injection) ##

```bash
sqlmap -u "http://example.com" --batch --dbs
```

## 6. Dalfox (XSS - Cross-Site Scripting) ##

```bash
dalfox url "http://example.com"
```


## 7. পূর্ণাঙ্গ সিস্টেম ও নেটওয়ার্ক স্ক্যানার (GUI / Enterprise Tools) ##

অটোমেটেড ড্যাশবোর্ড ও বিস্তারিত রিপোর্টের জন্য নিচের টুলগুলো সবচেয়ে বেশি ব্যবহৃত হয়:


• OpenVAS (Greenbone): ওপেন-সোর্স এবং সম্পূর্ণ ফ্রি নেটওয়ার্ক ভালনারেবিলিটি স্ক্যানার।

• Nessus: ইন্ডাস্ট্রি স্ট্যান্ডার্ড কমার্শিয়াল স্ক্যানার (হোম ল্যাবের জন্য Nessus Essentials ফ্রি)।

• OWASP ZAP: ওয়েব অ্যাপ্লিকেশন স্ক্যানিংয়ের জন্য ফ্রি ও ওপেন-সোর্স টুল।


## Passwords Crack ##

## 1. Hashcat ##

## 1. মৌলিক সিনট্যাক্স (Basic Syntax) ##

```bash
hashcat -m <hash_type> -a <attack_mode> <hash_file> <wordlist_or_mask>
```

## 2. রুলস ব্যবহার (-r): ওয়ার্ডলিস্টের শব্দগুলোকে পরিবর্তন (যেমন: বড় হাতের অক্ষর বা সংখ্যা যোগ) করে ক্র্যাক করা। ##

```bash
hashcat -m 0 -a 0 hashes.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```

## 3. ফলাফল সেভ করা (-o): ক্র্যাক হওয়া পাসওয়ার্ড নির্দিষ্ট ফাইলে সংরক্ষণ করা। ##

```bash
hashcat -m 0 -a 0 hashes.txt rockyou.txt -o cracked.txt
```

## 4. ক্র্যাক হওয়া পাসওয়ার্ড দেখা (--show): আগে ক্র্যাক হওয়া পাসওয়ার্ডগুলো potfile থেকে দেখা। ##

```bash
hashcat -m 0 hashes.txt --show
```
## 5. বাকি থাকা হ্যাশ দেখা (--left): যেগুলো এখনো ক্র্যাক হয়নি তা দেখা। ##

```bash
hashcat -m 0 hashes.txt --left
```
## 6. ইউজারনেমসহ ফাইল হ্যান্ডেল করা (--username): ফাইলে username:hash ফরম্যাট থাকলে। ##

```bash
hashcat -m 1000 hashes.txt rockyou.txt --username
```
## 7. সেশন সেভ ও রিজিউম (--session / --restore) ##

```bash
hashcat -m 0 hashes.txt rockyou.txt --session my_work
hashcat --restore --session my_work
```
## 8. হার্ডওয়্যার তথ্য দেখা (-I): উপলব্ধ CPU এবং GPU ডিভাইসগুলোর তালিকা দেখা। ##

```bash
hashcat -I
```
## 9. স্পিড ওয়ার্কলোড (-w): 1 (কম লোড) থেকে 4 (সর্বোচ্চ লোড/স্পিড) পর্যন্ত সেট করা। ##

```bash
hashcat -m 0 hashes.txt rockyou.txt -w 3 -O
```


## 2. John The Ripper ##

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --rules hash.txt
```
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --rules=Jumbo hash.txt
```
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --rules=All hash.txt
```
```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --mask='?w?d?d' hash.txt
```
```bash
cat list1.txt list2.txt | john --pipe hash.txt
```
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --min-length=8 --max-length=12 hash.txt
```





















