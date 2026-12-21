# Quick Commands — SOC Analyst Cheat Sheet

A compact command reference for daily SOC operations, endpoint investigation, log analysis, and basic incident response.

> **Purpose:** Quickly find the right command during an investigation without searching through multiple documentation files.
>
> **Scope:** Defensive security monitoring and authorized system investigation.
>
> **Note:** Some commands require Administrator or root privileges. Verify the environment and command output before drawing conclusions.

---

# 1. Linux — Essential Commands

## System Information

| Command | Purpose |
|---|---|
| `hostname` | Display hostname |
| `whoami` | Current user |
| `id` | User and group IDs |
| `uname -a` | Kernel and system information |
| `uptime` | System uptime |
| `date` | Current date and time |
| `timedatectl` | Time and timezone information |
| `free -h` | Memory usage |
| `df -h` | Disk usage |
| `lsblk` | Block devices |

## Users and Authentication

| Command | Purpose |
|---|---|
| `who` | Logged-in users |
| `w` | Users and their activity |
| `last` | Login history |
| `lastb` | Failed login history, if available |
| `getent passwd` | Account information |
| `getent group sudo` | Members of sudo group on systems using it |
| `sudo -l` | Current user's sudo permissions |
| `passwd -S username` | Account password status on supported systems |

## Processes

| Command | Purpose |
|---|---|
| `ps aux` | List processes |
| `ps -ef` | Detailed process list |
| `top` | Live process monitoring |
| `htop` | Interactive process monitoring, if installed |
| `pgrep -a process` | Find processes by name |
| `pstree -p` | Process tree |
| `ps -p PID -f` | Inspect a process by PID |

## Network

| Command | Purpose |
|---|---|
| `ip addr` | IP addresses |
| `ip route` | Routing table |
| `ip link` | Network interfaces |
| `ss -tulnp` | Listening TCP/UDP sockets |
| `ss -antp` | TCP connection states |
| `ip neigh` | Neighbor table |
| `dig example.com` | DNS lookup |
| `getent hosts example.com` | Resolve a hostname |
| `ping -c 4 IP` | Basic connectivity test |
| `traceroute IP` | Trace network route, if installed |

## Linux Logs

| Command | Purpose |
|---|---|
| `journalctl` | View systemd journal |
| `journalctl -p warning` | Warning and more severe messages |
| `journalctl -u ssh` | SSH service logs, if unit is named ssh |
| `journalctl -u sshd` | SSH service logs, if unit is named sshd |
| `journalctl -b` | Current boot logs |
| `journalctl --since today` | Logs since today |
| `journalctl -f` | Follow new journal entries |
| `tail -f /var/log/auth.log` | Follow authentication log on Debian-based systems |
| `tail -f /var/log/secure` | Follow authentication log on some RHEL-based systems |
| `grep -i "failed" FILE` | Search for failed events |

## File Investigation

| Command | Purpose |
|---|---|
| `ls -lah` | List files with details |
| `find /path -type f` | Find files |
| `stat FILE` | File metadata |
| `file FILE` | Identify file type |
| `sha256sum FILE` | Calculate SHA256 |
| `md5sum FILE` | Calculate MD5 |
| `strings FILE` | Display printable strings |
| `grep -R "text" /path` | Search recursively |
| `du -sh /path` | Directory size |

## Services and Persistence Review

| Command | Purpose |
|---|---|
| `systemctl --type=service` | List services |
| `systemctl status SERVICE` | Inspect service |
| `systemctl list-unit-files` | List installed unit files |
| `systemctl list-timers` | List scheduled systemd timers |
| `crontab -l` | Current user's cron jobs |
| `ls -la /etc/cron*` | Inspect cron directories |
| `systemctl is-enabled SERVICE` | Check service enablement |

---

# 2. Windows — Essential Commands

## System Information

| Command | Purpose |
|---|---|
| `hostname` | Computer name |
| `whoami` | Current user |
| `whoami /all` | User groups and privileges |
| `systeminfo` | System information |
| `ipconfig /all` | Network configuration |
| `Get-ComputerInfo` | Detailed system information |
| `Get-Date` | Current date and time |
| `Get-TimeZone` | Timezone information |
| `Get-CimInstance Win32_OperatingSystem` | OS details |

## Users and Groups

| Command | Purpose |
|---|---|
| `Get-LocalUser` | Local accounts |
| `Get-LocalGroup` | Local groups |
| `Get-LocalGroupMember Administrators` | Local Administrators members |
| `whoami /groups` | Current group membership |
| `whoami /priv` | Current privileges |
| `net user` | Local user information |
| `net localgroup` | Local group information |

## Processes and Services

| Command | Purpose |
|---|---|
| `Get-Process` | Running processes |
| `Get-Process -Id PID` | Inspect process |
| `Get-CimInstance Win32_Process` | Detailed process information |
| `Get-Service` | List services |
| `Get-CimInstance Win32_Service` | Detailed service information |
| `Get-ScheduledTask` | Scheduled tasks |
| `tasklist` | Process list |
| `Get-Process \| Sort-Object CPU -Descending` | Sort by CPU usage |

## Network

| Command | Purpose |
|---|---|
| `ipconfig /all` | IP configuration |
| `Get-NetAdapter` | Network adapters |
| `Get-NetIPAddress` | IP addresses |
| `Get-NetRoute` | Routing table |
| `Get-NetTCPConnection` | TCP connections |
| `Get-NetTCPConnection -State Established` | Established connections |
| `Get-NetTCPConnection -State Listen` | Listening ports |
| `Get-NetUDPEndpoint` | UDP endpoints |
| `Resolve-DnsName example.com` | DNS lookup |
| `Test-NetConnection HOST -Port 443` | TCP connectivity test |

## File Investigation

| Command | Purpose |
|---|---|
| `Get-ChildItem -Force` | List files including hidden items |
| `Get-Item FILE` | File information |
| `Get-FileHash FILE -Algorithm SHA256` | SHA256 hash |
| `Get-AuthenticodeSignature FILE` | Digital signature |
| `Get-Content FILE` | Read text file |
| `Select-String -Path FILE -Pattern "text"` | Search text |
| `Get-ChildItem -Recurse -File` | List files recursively |

## Security Status

| Command | Purpose |
|---|---|
| `Get-MpComputerStatus` | Defender status |
| `Get-MpThreat` | Defender threat information |
| `Get-MpThreatDetection` | Defender detections |
| `Get-NetFirewallProfile` | Firewall profile status |
| `Get-NetFirewallRule` | Firewall rules |

---

# 3. Windows Event Logs — Important Commands

## Read Events

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

```powershell
Get-WinEvent -LogName System -MaxEvents 20
```

```powershell
Get-WinEvent -LogName Application -MaxEvents 20
```

## Filter by Event ID

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20
```

Replace `4624` with the required Event ID.

## Important Event IDs

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4688 | Process creation |
| 4720 | Account created |
| 4732 | Member added to local security group |
| 4740 | Account locked out |
| 4672 | Special privileges assigned |
| 4719 | Audit policy changed |
| 1102 | Security audit log cleared |
| 7045 | Service installed |

## Sysmon

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 20
```

Important Sysmon IDs:

| Event ID | Meaning |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 7 | Image loaded |
| 10 | Process access |
| 11 | File creation |
| 12 | Registry object creation/deletion |
| 13 | Registry value set |
| 22 | DNS query |

## PowerShell Logging

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 20
```

Event ID 4104 can record script-block content when the relevant logging policy is enabled.

---

# 4. SIEM — Quick Reference

## Splunk Search Examples

Search all events:

```spl
index=*
```

Search Windows Security events:

```spl
index=windows sourcetype="WinEventLog:Security"
```

Find failed logons:

```spl
index=windows EventCode=4625
```

Find successful logons:

```spl
index=windows EventCode=4624
```

Find process creation:

```spl
index=windows EventCode=4688
```

Find Sysmon process creation:

```spl
index=windows EventCode=1
```

Count events by host:

```spl
index=windows
| stats count by host
```

Count failed logons by account:

```spl
index=windows EventCode=4625
| stats count by Account_Name
```

Show events over time:

```spl
index=windows
| timechart count
```

**Note:** Index names, sourcetypes, and field names depend on the Splunk data inputs and configuration. Verify the actual fields using your environment.

## Wazuh — Quick Reference

| Component | Purpose |
|---|---|
| Wazuh Agent | Collects endpoint telemetry |
| Wazuh Manager | Analyzes and manages security data |
| Wazuh Indexer | Stores and indexes data |
| Wazuh Dashboard | Displays alerts and security information |
| Rules | Identify patterns in collected events |
| Decoders | Interpret incoming log formats |
| FIM | File Integrity Monitoring |
| SCA | Security Configuration Assessment |

Useful investigation workflow:

1. Identify the affected agent.
2. Review the alert description.
3. Identify the rule ID and severity.
4. Inspect the original log.
5. Correlate with other endpoint events.
6. Record the findings.

---

# 5. File Hashing and Evidence Integrity

## Linux

```bash
sha256sum FILE
```

```bash
md5sum FILE
```

## Windows

```powershell
Get-FileHash FILE -Algorithm SHA256
```

## Important

A hash helps verify whether two copies of a file have identical contents.

It does not independently prove:

- Who created the file.
- Whether the file was malicious.
- Whether the file was modified before the first hash was calculated.
- Whether the entire evidence collection process was reliable.

---

# 6. Quick Investigation Workflow

When a security alert arrives, use this sequence as a starting point.

<escape>1.</escape> **Identify the affected system**

- Hostname
- Operating system
- IP address
- Current time and timezone

<escape>2.</escape> **Identify the affected user**

- Account name
- Group memberships
- Privileges
- Authentication events

<escape>3.</escape> **Inspect processes**

- Process name
- PID
- Parent PID
- Executable path
- Command line

<escape>4.</escape> **Inspect network activity**

- Local IP and port
- Remote IP and port
- Connection state
- Owning process

<escape>5.</escape> **Review logs**

- Windows Security
- System
- Sysmon
- PowerShell
- Relevant application logs

<escape>6.</escape> **Collect and document evidence**

- Original event records
- Timestamps
- Relevant hashes
- Commands used
- Investigation notes

<escape>7.</escape> **Reach a conclusion**

- Expected activity
- Suspicious activity requiring further investigation
- Confirmed incident, when evidence supports that conclusion

---

# 7. Common Command-Line Operators

## Linux

| Operator | Meaning |
|---|---|
| `\|` | Pipe output |
| `>` | Redirect output and overwrite destination |
| `>>` | Append output |
| `&&` | Run next command if previous succeeds |
| `;` | Run commands sequentially |
| `2>` | Redirect standard error |
| `-i` | Commonly means case-insensitive in tools such as grep |
| `-r` | Commonly means recursive in tools such as grep |

## PowerShell

| Operator | Meaning |
|---|---|
| `\|` | Pipeline |
| `>` | Redirect output |
| `$_` | Current pipeline object |
| `$variable` | Variable |
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-like` | Wildcard comparison |
| `-match` | Regular expression comparison |
| `-and` | Logical AND |
| `-or` | Logical OR |

---

# 8. SOC L1 Quick Checklist

Before closing an investigation, ask:

- [ ] Did I identify the affected host?
- [ ] Did I identify the affected account?
- [ ] Did I establish the relevant time window?
- [ ] Did I review the original logs?
- [ ] Did I inspect related processes?
- [ ] Did I review network activity?
- [ ] Did I correlate related Event IDs?
- [ ] Did I distinguish facts from assumptions?
- [ ] Did I preserve relevant evidence?
- [ ] Did I document my conclusion?
- [ ] Did I escalate when the evidence or severity required it?

---

# 9. Related Documentation

For deeper explanations, consult the following files in this repository:

| File | Purpose |
|---|---|
| `Linux/commands.md` | Linux command explanations |
| `SOC-Investigation-Commands.md` | SOC and Linux investigation commands |
| `system-logs.md` | Linux logging and log analysis |
| `Windows/Event-IDs.md` | Windows Event ID reference |
| `Windows/PowerShell-Commands.md` | PowerShell command explanations |

---

# 10. Personal Notes

Add frequently used commands and lessons from practical investigations.

## My Most Used Commands

| Command | Purpose | Example of Use |
|---|---|---|
| | | |
| | | |
| | | |

## Commands I Need to Practice

- 
- 
- 

> **Final principle:** This cheat sheet is a navigation tool, not a replacement for understanding. Learn what a command collects, what its output means, and when it is appropriate to use it.
