## tty_shell ##

python3 -c 'import pty; pty.spawn("/bin/bash")'

python -c 'import pty; pty.spawn("/bin/bash")'

export TERM=xterm

## Port Scan ##

nmap -sS -sV -sC -vv -T5 10.16.64.80 -oN Scane.txt -A

rustscan -a 10.16.64.80 --ulimit 5000 -- -A -sS -sV -sC -oN Scane_result.txt
