# LINUX

## Linux Administration Guide

---

## Purpose

Define Linux administration practices for Ubuntu servers, shell scripting, process management, file systems, networking, and security hardening. Linux is the backbone of modern infrastructure.

## Scope

All Linux server administration.

## Core Principles

1. **Security hardening** — Default deny, minimal attack surface
2. **Automation** — Script everything reproducible
3. **Monitoring** — Know what's happening on your servers
4. **Backups** — Test restores regularly
5. **Documentation** — Document everything you do

## Essential Commands

### System Information

```bash
# System info
uname -a                    # Kernel version
lsb_release -a              # OS version
cat /etc/os-release         # OS details
hostnamectl                 # Hostname info

# Resource usage
free -h                     # Memory usage
df -h                       # Disk usage
du -sh /var/log/*           # Directory sizes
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
pkill -f "node server"      # Kill by pattern

# Systemd
systemctl status nginx      # Service status
systemctl start nginx       # Start service
systemctl stop nginx        # Stop service
systemctl restart nginx     # Restart service
systemctl enable nginx      # Auto-start on boot
systemctl disable nginx     # Disable auto-start

# Journal logs
journalctl -u nginx -f      # Follow logs
journalctl -u nginx --since "1 hour ago"
```

### File Operations

```bash
# Find files
find /var/log -name "*.log" -mtime -7    # Modified in last 7 days
find / -size +100M -type f               # Files larger than 100MB
locate nginx.conf                        # Quick file search

# Text processing
grep -rn "error" /var/log/              # Search for text
awk '{print $1}' access.log             # Extract columns
sed -i 's/old/new/g' file.txt           # Find and replace

# File permissions
chmod 755 directory         # rwxr-xr-x
chmod 644 file.txt          # rw-r--r--
chown user:group file       # Change ownership
```

### Disk Management

```bash
# Disk usage
df -h                       # Filesystem usage
du -sh /var/log/*           # Directory sizes
ncdu /var                   # Interactive disk usage

# Partitioning
lsblk                       # List block devices
fdisk -l                    # Disk partitions

# Mounting
mount /dev/sdb1 /mnt/data   # Mount filesystem
umount /mnt/data            # Unmount
cat /etc/fstab              # Permanent mounts
```

## Shell Scripting

### Script Template

```bash
#!/bin/bash
set -euo pipefail

# Script: backup.sh
# Description: Automated backup script
# Usage: ./backup.sh

# Configuration
BACKUP_DIR="/var/backups"
DATE=$(date +%Y%m%d_%H%M%S)
LOG_FILE="/var/log/backup.log"

# Functions
log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

error() {
  log "ERROR: $*"
  exit 1
}

cleanup() {
  log "Cleaning up old backups..."
  find "$BACKUP_DIR" -name "backup_*.tar.gz" -mtime +30 -delete
}

# Main
main() {
  log "Starting backup..."
  
  mkdir -p "$BACKUP_DIR"
  
  tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" /var/www /etc/nginx
  
  cleanup
  
  log "Backup completed successfully"
}

# Error handling
trap 'error "Script failed at line $LINENO"' ERR

main "$@"
```

### Common Patterns

```bash
# Conditional execution
if [ -f "/etc/nginx/nginx.conf" ]; then
  echo "Nginx config exists"
fi

# Loops
for file in /var/log/*.log; do
  echo "Processing $file"
  gzip "$file"
done

# Functions with return values
get_cpu_usage() {
  local cpu_usage
  cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}')
  echo "$cpu_usage"
}

# Array handling
FILES=("file1.txt" "file2.txt" "file3.txt")
for file in "${FILES[@]}"; do
  echo "Processing $file"
done
```

## Security Hardening

### SSH Hardening

```bash
# /etc/ssh/sshd_config
Port 2222                          # Non-standard port
PermitRootLogin no                 # Disable root login
PasswordAuthentication no          # Key-based only
PubkeyAuthentication yes           # Enable public key
MaxAuthTries 3                     # Limit attempts
ClientAliveInterval 300            # Timeout
ClientAliveCountMax 2              # Max timeouts
AllowUsers deploy admin            # Whitelist users
```

### Firewall (UFW)

```bash
# Enable firewall
ufw enable

# Default policies
ufw default deny incoming
ufw default allow outgoing

# Allow specific ports
ufw allow 2222/tcp                 # SSH
ufw allow 80/tcp                   # HTTP
ufw allow 443/tcp                  # HTTPS

# Rate limiting
ufw limit 2222/tcp                 # Rate limit SSH

# Check status
ufw status verbose
```

### Fail2Ban

```bash
# Install
apt install fail2ban

# Configure
cat > /etc/fail2ban/jail.local << 'EOF'
[sshd]
enabled = true
port = 2222
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
EOF

# Service
systemctl enable fail2ban
systemctl start fail2ban
```

## Cron Jobs

```bash
# Edit crontab
crontab -e

# Common cron expressions
0 * * * *       # Every hour
0 0 * * *       # Every day at midnight
0 0 * * 0       # Every Sunday
0 0 1 * *       # First of every month

# Examples
0 2 * * * /opt/scripts/backup.sh          # Daily backup at 2am
*/5 * * * * /opt/scripts/check-health.sh  # Every 5 minutes
0 0 * * 0 /opt/scripts/cleanup.sh         # Weekly cleanup
```

## Common Mistakes

1. **Running as root** — Use sudo, not root
2. **No firewall** — Exposed to attacks
3. **No monitoring** — Blind to issues
4. **No backups** — Data loss risk
5. **Hardcoded passwords** — Use environment variables
6. **No log rotation** — Disk fills up
7. **No SSH hardening** — Brute force risk
8. **No updates** — Unpatched vulnerabilities

## Anti-Patterns

1. **Interactive editing in production** — Use scripts
2. **Manual server setup** — Use automation (Ansible, Terraform)
3. **No rollback plan** — Can't recover from changes
4. **Ignoring logs** — Missing critical issues
5. **No resource limits** — OOM killer triggers
6. **Running services as root** — Privilege escalation risk
7. **No security scanning** — Vulnerabilities go undetected
8. **No disaster recovery plan** — Unprepared for failures

## References

- The Linux Command Line by William Shotts
- Linux Administration: A Beginner's Guide
- Ubuntu Server Documentation
- Linux Security Cookbook
- CIS Benchmarks
