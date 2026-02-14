# Linux Threat Detection - Quick Reference

## Critical Detection Commands

### 🔴 INITIAL ACCESS - SSH

```bash
# SSH Brute Force Detection
grep "Failed password" /var/log/auth.log | wc -l
# HIGH: If > 50 in short timeframe = brute force

# Successful SSH from External IP
grep "Accepted password" /var/log/auth.log | grep -v "192.168\|10.0\|172.16"

# Trace SSH Activity
ausearch -i --ppid [SSH-SESSION-PID]
```

### 🔴 DISCOVERY - Post-Breach Commands

```bash
# Most Important: whoami (HIGH CONFIDENCE)
ausearch -i -x whoami
# Result: [parent process] = WHO LAUNCHED DISCOVERY

# Other Discovery Commands
ausearch -i -x id
ausearch -i -x uname
ausearch -i -x lscpu
ausearch -i -x systeminfo
```

### 🔴 PERSISTENCE - Cron Jobs

```bash
# Find Cron Job Changes
ausearch -i -f /etc/cron.d
ausearch -i -f /var/spool/cron

# Search Logs
grep "@reboot" /var/spool/cron/*
grep "nohup" /var/log/auth.log
```

### 🔴 PERSISTENCE - Systemd Services

```bash
# Find Service Creation
ausearch -i -f /etc/systemd/system
ausearch -i -f /lib/systemd/system

# Look for Suspicious Services
ls -la /lib/systemd/system/ | grep -v "^total\|^d"
```

### 🔴 PERSISTENCE - SSH Keys

```bash
# Monitor authorized_keys Changes
ausearch -i -f /.ssh/authorized_keys

# Find SSH Key Backdoors
# Look for: echo "ssh-rsa..." >> ~/.ssh/authorized_keys
```

### 🔴 PERSISTENCE - User Accounts

```bash
# Find New Users
grep "useradd" /var/log/auth.log
grep "usermod.*sudo" /var/log/auth.log

# Suspicious Users
cat /etc/passwd | grep -v "/nologin\|/false"
```

### 🔴 PRIVILEGE ESCALATION

```bash
# UID Change Detection (serviceuser → root)
ausearch -i -x pwnkit
# Check UID before and after

# Download to /tmp
ausearch -i -x gcc /tmp/pwnkit.c
ausearch -i -x chmod +x /tmp/
```

### 🔴 EXFILTRATION - Archive Creation

```bash
ausearch -i -x tar
ausearch -i -x zip
ausearch -i -x 7z

# Look for: /root /etc/ /home paths
```

### 🔴 EXFILTRATION - Data Transfer

```bash
ausearch -i -x scp
ausearch -i -x curl
ausearch -i -x wget
```

### 🔴 COMMAND & CONTROL - Malware Download

```bash
ausearch -i -x wget
ausearch -i -x curl
ausearch -i -x nc

# Look for: .tar.gz, .sh, .bin files
```

### 🔴 EXECUTION - Reverse Shells

```bash
# Critical Alert!
ausearch -i -x socat
ausearch -i -x nc
ausearch -i -x bash

# Check parent process
ausearch -i --pid [PARENT-PID]
```

## Process Tree Building Workflow

```bash
# 1. FIND SUSPICIOUS PROCESS
ausearch -i -x [command]
# Result: ppid=XXXX pid=XXXX uid=USER

# 2. GET PARENT
ausearch -i --pid XXXX
# Result: parent command, ppid=YYYY

# 3. GET GRANDPARENT
ausearch -i --pid YYYY
# Result: origin process

# 4. GET ALL CHILDREN
ausearch -i --ppid [ORIGIN-PID] | grep proctitle
# Results: ALL commands by attacker
```

## Attack Pattern Timeline

```
Failed SSH × 100
  ↓ [30 min later]
Accepted password (1 success)
  ↓ [5 sec later]
whoami, id, uname, lscpu
  ↓ [30 sec later]
authorized_keys modification
  ↓ [2 min later]
wget dota3.tar.gz
  ↓ [1 min later]
tar extraction to /tmp/.X26-unix
  ↓ [3 min later]
nohup initall (cryptominer starts)
  ↓ [10 min later]
Port 22 scanning 192.168 and 172.16

= COMPLETE BREACH DETECTED
```

## Red Flag Keywords

| Keyword | What It Means |
|---------|---------------|
| whoami | Attacker discovering identity (HIGH) |
| /tmp/.hidden | Malware staging location (HIGH) |
| nohup | Background execution (HIGH) |
| authorized_keys | SSH persistence (HIGH) |
| @reboot | Cron persistence (HIGH) |
| systemctl | Service persistence (HIGH) |
| dota3 | Known malware (CRITICAL) |
| xmrig | Cryptominer (HIGH) |
| socat | Reverse shell (CRITICAL) |

## Multi-Source Detection Example

```
AUDITD: ausearch -i -x whoami
  ↓ ppid=3898

AUDITD: ausearch -i --pid 3898
  ↓ /opt/trypingme/app.py

WEB LOG: /var/log/nginx/access.log
  ↓ POST /upload.php 200

VERDICT: Web application exploited, attacker running commands
```

---

**Bookmark this page for quick reference during incident response!**
