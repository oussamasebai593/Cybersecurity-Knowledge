# Linux SOC Investigation Commands

**Category:** Cybersecurity / SOC / Incident Response / DFIR  
**Level:** Beginner → Advanced  
**Primary Environment:** Ubuntu / Debian / Kali Linux  
**Purpose:** Investigate suspicious activities, analyze system logs, inspect processes, review network connections, identify potential indicators of compromise (IOCs), and collect defensive investigation evidence.

---

# 1. Investigation Fundamentals

## 1.1 The SOC Investigation Workflow

A Linux investigation should follow a structured methodology.

| Phase | Objective |
|---|---|
| 1. Initial Assessment | Understand the alert and affected system |
| 2. System Identification | Identify hostname, OS, kernel and current time |
| 3. User Investigation | Review accounts and authentication activity |
| 4. Process Investigation | Identify suspicious processes and execution relationships |
| 5. Network Investigation | Inspect connections, listening ports and DNS activity |
| 6. Log Analysis | Examine authentication, system and application logs |
| 7. File Investigation | Examine suspicious files and their metadata |
| 8. Persistence Investigation | Review mechanisms that allow programs to run automatically |
| 9. Evidence Collection | Preserve relevant information and timestamps |
| 10. Reporting | Document findings, conclusions and recommendations |

**Important principle:**

Do not immediately assume that an alert represents a confirmed attack.

An alert is an indication that something requires investigation, not proof of compromise.

---

# 2. Initial System Assessment

Before investigating anything, establish the identity and state of the affected machine.

## 2.1 System Identification

| Command | Purpose |
|---|---|
| `hostname` | Identify the machine |
| `hostnamectl` | Display system information |
| `uname -a` | Display kernel information |
| `cat /etc/os-release` | Identify Linux distribution |
| `uptime` | Display system uptime |
| `date -u` | Display current UTC time |
| `timedatectl` | Display timezone and clock configuration |
| `whoami` | Identify current user |
| `id` | Display user and group identifiers |

**Investigation commands:**

```bash
hostnamectl
cat /etc/os-release
uname -a
uptime
date -u
timedatectl
```

### Why is this important?

Imagine that your SOC receives an alert from a server.

You need to establish:

- Which server generated the alert?
- Which Linux distribution is running?
- What kernel version is installed?
- What is the system's timezone?
- Has the system recently restarted?

These details help you interpret the evidence correctly.

## 2.2 System Resource Inspection

```bash
free -h
df -h
lsblk
uptime
```

Investigate unusual resource consumption:

```bash
top
ps aux --sort=-%cpu | head -20
ps aux --sort=-%mem | head -20
```

**SOC relevance:**

Unexpected resource consumption can indicate a misconfigured application, resource exhaustion, or potentially suspicious activity. It must be investigated in context.

---

# 3. User and Authentication Investigation

This section is particularly important when investigating unauthorized access or suspicious login activity.

## 3.1 Identify Users

| Command | Purpose |
|---|---|
| `whoami` | Current username |
| `id username` | User and group information |
| `getent passwd` | Enumerate account records |
| `getent group` | Enumerate group records |
| `getent group sudo` | Inspect sudo group membership on Debian-based systems |
| `last` | Review login history |
| `lastlog` | Review last login information |
| `who` | Review current sessions |
| `w` | Display active sessions |

**Examples:**

```bash
getent passwd
getent group sudo
who
w
last
lastlog
```

### What should an analyst investigate?

- Unexpected accounts.
- Accounts with unusual privileges.
- Unfamiliar login sessions.
- Unexpected account activity.
- Differences between normal and unusual login patterns.

An unfamiliar username alone does not prove malicious activity.

## 3.2 Investigate Failed SSH Authentication

On Debian and Ubuntu systems, authentication events are commonly found in:

```text
/var/log/auth.log
```

Search for failed authentication:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

Search for successful SSH authentication:

```bash
sudo grep -i "accepted password" /var/log/auth.log
```

Search for public-key authentication:

```bash
sudo grep -i "accepted publickey" /var/log/auth.log
```

Search for SSH-related events:

```bash
sudo grep -i "sshd" /var/log/auth.log
```

Count failed authentication events:

```bash
sudo grep -ic "failed password" /var/log/auth.log
```

Review recent entries:

```bash
sudo tail -n 100 /var/log/auth.log
```

### Using journalctl

```bash
sudo journalctl -u ssh
```

Follow new SSH events:

```bash
sudo journalctl -u ssh -f
```

Filter by time:

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

Filter by a time interval:

```bash
sudo journalctl -u ssh \
  --since "2026-12-21 08:00:00" \
  --until "2026-12-21 10:00:00"
```

**Important:** On some distributions, the SSH service is named `sshd` rather than `ssh`.

## 3.3 Investigate Sudo Activity

Sudo activity can help identify administrative operations.

```bash
sudo grep -i "sudo" /var/log/auth.log
```

Search for commands executed through sudo:

```bash
sudo grep -i "COMMAND=" /var/log/auth.log
```

Inspect sudo configuration:

```bash
sudo visudo -c
```

Display sudo group membership:

```bash
getent group sudo
```

### Investigation questions

1. Which account executed the command?
2. When was it executed?
3. Was the action expected?
4. Was the account authorized to perform it?
5. Does the activity correlate with another event?

---

# 4. Process Investigation

A process is an executing instance of a program.

During an investigation, you need to understand what is running, which user started it, and how it relates to other processes.

## 4.1 Enumerate Running Processes

```bash
ps aux
```

Display detailed process relationships:

```bash
ps -ef
```

Display process hierarchy:

```bash
pstree -p
```

Display process information:

```bash
ps -p PID -o pid,ppid,user,group,%cpu,%mem,etime,cmd
```

Replace `PID` with the actual process identifier.

## 4.2 Investigate Resource-Intensive Processes

Display processes consuming the most CPU:

```bash
ps aux --sort=-%cpu | head -20
```

Display processes consuming the most memory:

```bash
ps aux --sort=-%mem | head -20
```

Display processes belonging to a specific user:

```bash
ps -u username -f
```

## 4.3 Investigate a Specific Process

```bash
ps -p 1234 -f
```

Inspect its executable path:

```bash
sudo readlink -f /proc/1234/exe
```

Inspect its command-line arguments:

```bash
sudo tr '\0' ' ' < /proc/1234/cmdline
```

Inspect its parent process:

```bash
ps -o pid,ppid,user,cmd -p 1234
```

Inspect its open file descriptors:

```bash
sudo ls -lah /proc/1234/fd/
```

Inspect its process status:

```bash
cat /proc/1234/status
```

### What should a SOC analyst look for?

- An unexpected executable path.
- An unusual parent process.
- A process running under an unexpected account.
- Unexpected network connections.
- Unusual execution arguments.
- Unexpected access to sensitive files.

**Important:** Process information is volatile. It may disappear when a process terminates or the system restarts. Record relevant observations promptly.

---

# 5. Network Investigation

This section helps investigate suspicious connections and unexpected network services.

## 5.1 Inspect Active and Listening Connections

```bash
sudo ss -tulnp
```

Meaning:

| Option | Description |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Associated process information |

Display established TCP connections:

```bash
sudo ss -tn state established
```

Display listening TCP ports:

```bash
sudo ss -ltnp
```

Display listening UDP ports:

```bash
sudo ss -lunp
```

Inspect a particular port:

```bash
sudo ss -tulnp | grep ':22'
```

## 5.2 Identify Network Interfaces

```bash
ip addr
ip link
ip route
ip neigh
```

These commands help identify:

- IP addresses.
- Network interfaces.
- Default gateways.
- Routing information.
- Neighbor information.

## 5.3 Investigate DNS

```bash
cat /etc/resolv.conf
```

Perform DNS queries:

```bash
dig example.com
```

Display DNS information:

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com TXT
```

Inspect resolver status:

```bash
resolvectl status
```

## 5.4 Inspect Network Traffic

Display network interfaces:

```bash
ip -br addr
```

Capture network traffic in an authorized investigation:

```bash
sudo tcpdump -i any -nn -c 100
```

Capture DNS traffic:

```bash
sudo tcpdump -i any -nn port 53
```

Capture traffic to a file for later examination:

```bash
sudo tcpdump -i any -nn -w investigation.pcap
```

Read an existing capture:

```bash
tcpdump -nn -r investigation.pcap
```

**SOC relevance:**

Network evidence can help establish:

- Whether a process communicated externally.
- Which remote addresses were involved.
- Whether unexpected services are listening.
- Whether DNS resolution is functioning normally.
- Whether network behavior corresponds to the alert.

---

# 6. Log Investigation and Analysis

Logs are among the most important sources of evidence in a SOC investigation.

## 6.1 Important Log Sources

| Log Source | Investigation Purpose |
|---|---|
| `/var/log/auth.log` | Authentication events on Debian-based systems |
| `/var/log/syslog` | General system events |
| `/var/log/kern.log` | Kernel-related events |
| `/var/log/dpkg.log` | Package installation and removal |
| `/var/log/audit/audit.log` | Linux audit events when auditd is configured |
| `journalctl` | Systemd journal records |

Not all files are present on every distribution.

## 6.2 Search for Important Events

Search for errors:

```bash
sudo grep -i "error" /var/log/syslog
```

Search for warnings:

```bash
sudo grep -i "warning" /var/log/syslog
```

Search for authentication failures:

```bash
sudo grep -i "failed" /var/log/auth.log
```

Search for kernel events:

```bash
sudo journalctl -k
```

Display recent system logs:

```bash
sudo journalctl -n 200
```

## 6.3 Analyze Logs by Time

Display events from the last hour:

```bash
sudo journalctl --since "1 hour ago"
```

Display events from the last day:

```bash
sudo journalctl --since "24 hours ago"
```

Display events between two timestamps:

```bash
sudo journalctl \
  --since "2026-12-21 08:00:00" \
  --until "2026-12-21 12:00:00"
```

Filter logs by priority:

```bash
sudo journalctl -p err
sudo journalctl -p warning
```

## 6.4 Analyze Logs Using Pipelines

Count SSH authentication failures:

```bash
sudo grep -i "failed password" /var/log/auth.log | wc -l
```

Find unique source IP addresses in matching SSH failure messages:

```bash
sudo grep -i "failed password" /var/log/auth.log \
  | awk '{print $(NF-3)}' \
  | sort -u
```

Count occurrences of each extracted source IP:

```bash
sudo grep -i "failed password" /var/log/auth.log \
  | awk '{print $(NF-3)}' \
  | sort \
  | uniq -c \
  | sort -nr
```

**Note:** Log formats vary. Always inspect the original matching lines before trusting field extraction. The example above is intended for common OpenSSH authentication messages.

---

# 7. File and Artifact Investigation

When investigating a suspicious file, do not immediately execute it.

Start with metadata and integrity information.

## 7.1 Identify File Type

```bash
file suspicious_file
```

Display file metadata:

```bash
stat suspicious_file
```

Display file size:

```bash
du -h suspicious_file
```

Display file permissions:

```bash
ls -lah suspicious_file
```

## 7.2 Calculate File Hashes

```bash
md5sum suspicious_file
sha1sum suspicious_file
sha256sum suspicious_file
sha512sum suspicious_file
```

Example:

```bash
sha256sum suspicious_file
```

Record the SHA-256 hash as an IOC candidate.

A hash can help correlate the same file across different systems and investigation records.

## 7.3 Inspect File Timestamps

```bash
stat suspicious_file
```

Important timestamps:

| Timestamp | Meaning |
|---|---|
| Access (atime) | Last access time, subject to filesystem behavior |
| Modify (mtime) | Last content modification |
| Change (ctime) | Last inode metadata change |

**Important:** Linux `ctime` is not creation time. Timestamp interpretation can also be affected by filesystem settings and clock differences.

## 7.4 Find Recently Modified Files

Example: Find regular files modified within the last 24 hours.

```bash
sudo find /var/log -type f -mmin -1440
```

Find files modified within the last hour:

```bash
sudo find /etc -type f -mmin -60
```

These searches generate leads, not proof of malicious activity.

## 7.5 Inspect File Contents Safely

```bash
less suspicious_file
```

For text-based files:

```bash
strings suspicious_file | head -100
```

Check file permissions and ownership:

```bash
stat suspicious_file
```

Avoid executing unknown files during initial investigation.

---

# 8. Persistence Investigation

Persistence refers to mechanisms that allow a program or service to continue running automatically after a restart or user login.

A defensive investigation should examine common persistence locations.

## 8.1 Cron Jobs

Display the current user's scheduled tasks:

```bash
crontab -l
```

Review another user's crontab with appropriate privileges:

```bash
sudo crontab -u username -l
```

Inspect system-wide scheduled tasks:

```bash
ls -lah /etc/cron.d/
ls -lah /etc/cron.daily/
ls -lah /etc/cron.hourly/
```

Inspect the system-wide crontab:

```bash
sudo cat /etc/crontab
```

## 8.2 Systemd Services

List active services:

```bash
systemctl list-units --type=service --state=running
```

List enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Inspect a service:

```bash
systemctl status service_name
```

Display service configuration:

```bash
systemctl cat service_name
```

Inspect service logs:

```bash
sudo journalctl -u service_name
```

## 8.3 Startup Locations

Inspect common system startup locations:

```bash
ls -lah /etc/systemd/system/
ls -lah /usr/lib/systemd/system/
ls -lah /etc/init.d/
```

Inspect user-level autostart entries:

```bash
ls -lah ~/.config/autostart/
```

**Investigation questions:**

- Is the service expected?
- Who installed or configured it?
- Does the executable path make sense?
- Is the service enabled?
- Does its configuration match the organization's baseline?

Do not assume that an unfamiliar service is malicious without validating its origin and purpose.

---

# 9. Linux Audit Investigation

The Linux Audit Framework provides an additional source of security-relevant events when configured.

## 9.1 Audit Service Status

```bash
sudo systemctl status auditd
```

Check audit rules:

```bash
sudo auditctl -l
```

Display audit status:

```bash
sudo auditctl -s
```

## 9.2 Search Audit Records

```bash
sudo ausearch -ts today
```

Search for authentication-related events:

```bash
sudo ausearch -m USER_LOGIN
```

Search for events associated with a particular executable:

```bash
sudo ausearch -x /usr/bin/sudo
```

Search by user ID:

```bash
sudo ausearch -ua 1000
```

## 9.3 Generate Audit Reports

```bash
sudo aureport
```

Authentication report:

```bash
sudo aureport --auth
```

Login report:

```bash
sudo aureport --login
```

**Important:** Audit results depend on the rules and events actually collected. The absence of an event does not necessarily prove that the activity never occurred.

---

# 10. Evidence Collection and Preservation

This section introduces important DFIR principles.

## 10.1 Record Investigation Context

Create an investigation directory:

```bash
mkdir -p ~/SOC-Investigations/CASE-001
```

Record system information:

```bash
hostnamectl > system-information.txt
date -u >> system-information.txt
uname -a >> system-information.txt
```

Record process information:

```bash
ps aux > process-list.txt
```

Record network information:

```bash
sudo ss -tulnp > network-connections.txt
```

Record current user sessions:

```bash
who > logged-in-users.txt
```

Calculate evidence hashes:

```bash
sha256sum process-list.txt network-connections.txt \
  logged-in-users.txt > evidence-hashes.txt
```

## 10.2 Evidence Preservation Principles

1. Record the investigation date and timezone.
2. Record the hostname and system identity.
3. Preserve original evidence whenever possible.
4. Record the source of every collected artifact.
5. Calculate cryptographic hashes for collected files.
6. Maintain an evidence collection log.
7. Document who collected and accessed the evidence.
8. Avoid modifying the investigated system unnecessarily.

**Important DFIR distinction:**

A normal live investigation is not equivalent to a forensic disk image.

Commands such as `ps`, `ss` and `journalctl` collect information from a running system. They may not provide a complete or forensically verified picture of the machine.

For formal forensic work, use an approved evidence acquisition procedure and document chain of custody.

---

# 11. Practical SOC Investigation Scenarios

The following scenarios connect Linux commands to realistic SOC responsibilities.

## Scenario 1 — Suspicious SSH Authentication Activity

**Alert:** Multiple failed SSH authentication attempts.

Investigation:

```bash
sudo grep -i "failed password" /var/log/auth.log | tail -50
```

Review successful logins:

```bash
sudo grep -i "accepted" /var/log/auth.log | tail -50
```

Review active sessions:

```bash
who
w
```

Review SSH service events:

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

**Questions to answer:**

- Are there repeated failures?
- Are successful logins present?
- Which accounts were involved?
- Is the source activity expected?
- Does the activity correlate with other events?

**Expected deliverable:** SSH Authentication Investigation Report.

---

## Scenario 2 — Suspicious Process Detection

**Alert:** An endpoint monitoring system identifies an unusual process.

Investigation:

```bash
ps aux --sort=-%cpu | head -20
```

Inspect the process:

```bash
ps -p PID -o pid,ppid,user,etime,cmd
```

Inspect its executable:

```bash
sudo readlink -f /proc/PID/exe
```

Inspect its open descriptors:

```bash
sudo ls -lah /proc/PID/fd/
```

Inspect related network connections:

```bash
sudo ss -tunap
```

**Questions to answer:**

- Which user owns the process?
- What is its parent process?
- Where is its executable located?
- Does it communicate with external systems?
- Is the process expected in this environment?

**Expected deliverable:** Suspicious Process Investigation Report.

---

## Scenario 3 — Unexpected Listening Port

**Alert:** An endpoint monitoring system reports an unfamiliar listening port.

Investigation:

```bash
sudo ss -lntup
```

Identify the associated process and inspect it:

```bash
ps -p PID -f
```

Inspect the executable:

```bash
sudo readlink -f /proc/PID/exe
```

Inspect the service:

```bash
systemctl status service_name
```

**Questions to answer:**

- Which process owns the port?
- Is the service authorized?
- Is the port expected?
- When did the service start?
- Are there relevant service logs?

**Expected deliverable:** Network Service Investigation Report.

---

## Scenario 4 — Unexpected System Service

**Alert:** A monitoring system detects a newly enabled service.

Investigation:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Inspect the service:

```bash
systemctl status service_name
```

Inspect its configuration:

```bash
systemctl cat service_name
```

Review service logs:

```bash
sudo journalctl -u service_name
```

**Questions to answer:**

- Is the service legitimate?
- What executable does it launch?
- Which account does it use?
- Is the service configured to start automatically?
- Is there an approved change record?

**Expected deliverable:** Systemd Service Investigation Report.

---

## Scenario 5 — Suspicious File Investigation

**Alert:** An endpoint monitoring system identifies an unfamiliar executable.

Investigation:

```bash
file suspicious_file
stat suspicious_file
ls -lah suspicious_file
sha256sum suspicious_file
```

Inspect readable strings:

```bash
strings suspicious_file | head -100
```

**Questions to answer:**

- What is the file type?
- What are its permissions?
- What is its SHA-256 hash?
- Where was it found?
- Is its origin known?
- Does its metadata correlate with the incident timeline?

**Expected deliverable:** Suspicious File Analysis Report.

---

# 12. SOC Investigation Report Template

Every investigation should produce a structured report.

## Incident Information

| Field | Information |
|---|---|
| Case ID | CASE-001 |
| Hostname | |
| Operating System | |
| Alert Source | |
| Alert Severity | |
| Investigation Date | |
| Analyst | |
| Investigation Status | Open / Closed |

## Investigation Summary

Describe the alert and why it requires investigation.

## Evidence Collected

| Evidence ID | Artifact | Source | SHA-256 |
|---|---|---|---|
| E001 | | | |
| E002 | | | |
| E003 | | | |

## Timeline

| Timestamp (UTC) | Event | Evidence Source |
|---|---|---|
| | | |
| | | |
| | | |

## Findings

Document:

- Confirmed observations.
- Suspicious indicators.
- Relevant system activity.
- Supporting evidence.
- Alternative explanations.

## Conclusion

Classify the investigation as one of the following, according to the organization's procedure:

- Confirmed malicious activity.
- Suspicious activity requiring further investigation.
- Benign activity.
- False positive.
- Inconclusive due to insufficient evidence.

## Recommendations

Document appropriate remediation, monitoring and prevention recommendations.

---

# 13. Important SOC and DFIR Concepts

| Concept | Definition |
|---|---|
| IOC | Indicator of Compromise |
| IOA | Indicator of Attack |
| TTP | Tactics, Techniques and Procedures |
| PID | Process Identifier |
| PPID | Parent Process Identifier |
| EDR | Endpoint Detection and Response |
| SIEM | Security Information and Event Management |
| DFIR | Digital Forensics and Incident Response |
| IR | Incident Response |
| RCA | Root Cause Analysis |
| Timeline Analysis | Reconstruction of events over time |
| Chain of Custody | Documented history of evidence handling |
| False Positive | Alert that does not represent the suspected malicious activity |

---

# 14. Official Documentation

Use these references to verify commands and understand their behavior.

| Resource | URL |
|---|---|
| Linux Manual Pages | https://man7.org/linux/man-pages/ |
| systemd Documentation | https://www.freedesktop.org/software/systemd/man/ |
| Linux Audit | https://github.com/linux-audit/audit-userspace |
| OpenSSH Manual | https://www.openssh.com/manual.html |
| Wireshark Documentation | https://www.wireshark.org/docs/ |
| TCPDump Manual | https://www.tcpdump.org/manpages/tcpdump.1.html |
| MITRE ATT&CK | https://attack.mitre.org/ |
| NIST Computer Security Incident Handling Guide | https://csrc.nist.gov/pubs/sp/800/61/r3/final |

---

# 15. Practical Training Checklist

Track your practical progress.

### System Investigation

- [ ] Identify Linux distribution and kernel.
- [ ] Inspect system uptime.
- [ ] Identify logged-in users.
- [ ] Review system resource consumption.

### Authentication Investigation

- [ ] Identify failed SSH authentication attempts.
- [ ] Identify successful SSH authentication events.
- [ ] Review sudo activity.
- [ ] Review login history.

### Process Investigation

- [ ] Enumerate running processes.
- [ ] Identify parent and child processes.
- [ ] Inspect executable paths.
- [ ] Review process ownership.

### Network Investigation

- [ ] Identify listening ports.
- [ ] Inspect established connections.
- [ ] Identify processes associated with network sockets.
- [ ] Perform DNS investigations.

### Log Investigation

- [ ] Analyze authentication logs.
- [ ] Analyze system logs.
- [ ] Filter logs by time.
- [ ] Extract and count relevant events.

### File Investigation

- [ ] Inspect file metadata.
- [ ] Calculate SHA-256 hashes.
- [ ] Identify file types.
- [ ] Record suspicious file information.

### Persistence Investigation

- [ ] Review cron jobs.
- [ ] Review enabled systemd services.
- [ ] Inspect service configurations.
- [ ] Review user autostart locations.

### Evidence and Reporting

- [ ] Create an investigation directory.
- [ ] Collect relevant evidence.
- [ ] Record timestamps.
- [ ] Calculate evidence hashes.
- [ ] Prepare an investigation report.

---

**Document Status:** Living SOC Investigation Reference

**Last Updated:** 2026-12-21

**Core Principle:** Investigate first, correlate evidence, validate hypotheses, and document conclusions. Never classify an event as malicious based on a single indicator without sufficient supporting context.
