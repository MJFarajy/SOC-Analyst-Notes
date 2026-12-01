
# Linux Commands for SOC Analysts

This document contains useful Linux commands for system monitoring, troubleshooting, and basic security investigations.

## 1. User and System Information

| Command | Description |
|---|---|
| `whoami` | Display the current username |
| `id` | Display user and group information |
| `hostname` | Display the system hostname |
| `uname -a` | Display system information |
| `uptime` | Show how long the system has been running |
| `date` | Display the current date and time |

## 2. Process Monitoring

| Command | Description |
|---|---|
| `ps aux` | List running processes |
| `top` | Monitor system processes in real time |
| `pgrep firefox` | Find processes by name |
| `systemctl --failed` | List failed system services |

## 3. Network Monitoring

| Command | Description |
|---|---|
| `ip addr` | Display network interfaces and IP addresses |
| `ip route` | Display the routing table |
| `ss -tuln` | Show listening TCP and UDP ports |
| `ss -tpn` | Display TCP connections and associated processes (where permitted) |
| `ping -c 4 8.8.8.8` | Test network connectivity |

## 4. Log Analysis

System logs are important sources of information during security investigations.

| Command | Description |
|---|---|
| `journalctl` | View system logs |
| `journalctl -b` | View logs from the current boot |
| `journalctl -p err` | Display error-level messages |
| `journalctl -u ssh` | View SSH service logs |
| `last` | Show previous login sessions |
| `grep -i "failed" /var/log/auth.log` | Search authentication logs for failed events |

Note: Some log files require administrator permissions. The location of authentication logs may vary between Linux distributions.

## 5. File and Directory Management

| Command | Description |
|---|---|
| `pwd` | Display the current directory |
| `ls -lah` | List files with details |
| `cd /var/log` | Change directory |
| `cat filename` | Display file contents |
| `less filename` | Read a file page by page |
| `tail -f /var/log/syslog` | Monitor a log file in real time |

## 6. Useful Security Investigation Commands

- `who`: Display currently logged-in users.
- `w`: Show logged-in users and their activity.
- `find /tmp -type f`: List regular files in the temporary directory.
- `stat filename`: Display file metadata.
- `sha256sum filename`: Calculate a file's SHA-256 hash.

## 7. SOC Analyst Notes

When investigating a Linux system, an analyst should pay attention to:

- Unusual login activity.
- Unexpected running processes.
- Suspicious network connections.
- Unusual system services.
- Authentication failures.
- Unexpected changes to important files.

## References

- Linux Manual Pages: https://man7.org/linux/man-pages/
- Ubuntu Documentation: https://documentation.ubuntu.com/

---

**Author:** MJFarajy

**Project:** SOC-Analyst-Notes
