# Best Practices for Linux Threat Detection

## Detection Approach

1. **Understand MITRE ATT&CK**
   - Map threats to tactics/techniques
   - Build detection rules per phase

2. **Process Tree Analysis**
   - Always trace back to origin
   - Understand parent processes
   - Build complete attack chain

3. **Multi-Source Detection**
   - Auditd for process tracing
   - Auth logs for SSH/user events
   - Web logs for application exploits
   - Network logs for connections

4. **Baseline Building**
   - Monitor 2-4 weeks
   - Document normal activity
   - Create whitelists
   - Alert on anomalies

## Investigation Workflow

```
Alert triggered
  ↓
Find suspicious process
  ↓
Build process tree
  ↓
Identify origin
  ↓
Check for persistence
  ↓
Hunt lateral movement
  ↓
Confirm attack
  ↓
Respond
```

