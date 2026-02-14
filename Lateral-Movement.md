# Lateral Movement

## Internal Network Scanning

### Tools
```bash
# Nmap
nmap -sP 192.168.1.0/24

# Ping sweep
for ip in 192.168.1.{1..254}; do ping -c 1 $ip & done

# Netcat
for ip in 192.168.1.{1..254}; do nc -w 1 $ip 22 done

# Built-in tools
arp -a
route -n
```

## Exploitation of Internal Services

### Common Targets
- SSH (weak passwords)
- Database (default creds)
- Internal web apps
- NFS shares
- SMTP/POP3

### Detection
```bash
# Monitor network scanning
ausearch -i -x nmap
ausearch -i -x ping

# Monitor SSH attempts
grep "Failed\|Accepted" /var/log/auth.log

# Monitor lateral connections
netstat -tnlp
```

