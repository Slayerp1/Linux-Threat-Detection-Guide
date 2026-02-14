# Troubleshooting Linux Threat Detection

## Auditd Issues

### Auditd Not Logging
```bash
systemctl status auditd
systemctl start auditd
auditctl -l  # List loaded rules
```

### Buffer Overflow
```bash
auditctl -s  # Check status
auditctl -b 8192  # Increase buffer
```

### Rules Not Matching
```bash
# Check syntax
auditctl -a exit,always -f /path -k key
# Verify with: auditctl -l
```

## Performance Issues

### Too Many Logs
```bash
# Filter by specific paths
-f /etc/shadow  # Single file

# Filter by architecture
-F arch=b64  # Only 64-bit
```

### High CPU Usage
```bash
# Reduce logging scope
# Use specific rules only
# Monitor important files only
```

## Investigation Issues

### Can't Find Process
```bash
# Process may have exited
# Check auth.log for related events
# Look for SSH sessions
```

### Incomplete Tree
```bash
# Some processes not logged
# May need EDR for complete visibility
# Check application logs too
```

