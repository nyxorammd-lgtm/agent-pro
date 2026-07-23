# Linux Skills

## Linux Administration Skills Collection

---

## Purpose

Provide specialized skills for Linux administration including system management, security, and automation.

## Skills

### System Administration Skill

```
Purpose: Manage Linux systems effectively
Thinking Model: Automate everything, monitor everything
Workflow: 1. Assess needs 2. Configure 3. Automate 4. Monitor
Rules: Use automation, monitor resources, keep updated
Checklist: Services, resources, security, backups
Decision Tree: Based on system requirements and team expertise
Anti-Patterns: Manual management, no monitoring, no backups
References: Linux Administration Best Practices, Ubuntu Docs
```

### Security Hardening Skill

```
Purpose: Secure Linux systems
Thinking Model: Default deny, minimal attack surface
Workflow: 1. Assess risks 2. Harden 3. Test 4. Monitor
Rules: SSH hardening, firewall, fail2ban, minimal packages
Checklist: SSH, firewall, fail2ban, updates, monitoring
Decision Tree: Based on system exposure and data sensitivity
Anti-Patterns: No firewall, running as root, no updates
References: CIS Benchmarks, Linux Security Cookbook
```

### Shell Scripting Skill

```
Purpose: Write effective shell scripts
Thinking Model: Script everything reproducible
Workflow: 1. Identify task 2. Write script 3. Test 4. Automate
Rules: Use set -euo pipefail, handle errors, log output
Checklist: Error handling, logging, idempotency, documentation
Decision Task: Based on task complexity and frequency
Anti-Patterns: No error handling, hardcoded values, no logging
References: The Linux Command Line, Bash Best Practices
```

### Automation Skill

```
Purpose: Automate system tasks
Thinking Model: If you do it twice, script it
Workflow: 1. Identify repetitive task 2. Script 3. Test 4. Schedule
Rules: Idempotent, tested, documented, monitored
Checklist: Scripting, scheduling, monitoring, documentation
Decision Tree: Based on task complexity and frequency
Anti-Patterns: Manual repetition, no testing, no documentation
References: Ansible, Terraform, Cron Best Practices
```

## Common Linux Commands

### System Information

```bash
# System info
uname -a                    # Kernel version
lsb_release -a              # OS version
hostnamectl                 # Hostname info

# Resource usage
free -h                     # Memory usage
df -h                       # Disk usage
top -bn1 | head -20         # Process overview

# Network
ip addr show                # Network interfaces
ss -tlnp                    # Listening ports
curl ifconfig.me            # Public IP
```

### Process Management

```bash
# Process operations
ps aux | grep node          # Find processes
kill -9 <PID>               # Force kill
kill -15 <PID>              # Graceful stop

# Systemd
systemctl status nginx      # Service status
systemctl start nginx       # Start service
systemctl stop nginx        # Stop service
systemctl restart nginx     # Restart service
```

### File Operations

```bash
# Find files
find /var/log -name "*.log" -mtime -7    # Modified in last 7 days
find / -size +100M -type f               # Files larger than 100MB

# Text processing
grep -rn "error" /var/log/              # Search for text
awk '{print $1}' access.log             # Extract columns
```

## References

- The Linux Command Line
- Linux Administration: A Beginner's Guide
- Ubuntu Server Documentation
- CIS Benchmarks
