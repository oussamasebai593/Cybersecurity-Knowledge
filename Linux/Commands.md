# Linux Commands — Technical Reference

**Category:** Linux / System Administration / Cybersecurity  
**Level:** Beginner → Intermediate  
**Purpose:** Practical command reference for daily Linux operations, troubleshooting, system monitoring, and defensive security investigations.

---

## 1. Basic Navigation & File Management

### 1.1 Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Display the current working directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -la` | Display all files, including hidden files |
| `ls -lh` | Display file sizes in human-readable format |
| `cd /path` | Navigate to a specific directory |
| `cd ..` | Move to the parent directory |
| `cd ~` | Move to the home directory |
| `cd -` | Return to the previous directory |
| `tree` | Display directory structure |

**Practical examples:**

```bash
pwd
ls -lah /var/log
cd /etc
tree -L 2
```

### 1.2 File and Directory Management

| Command | Description |
|---|---|
| `touch file.txt` | Create an empty file |
| `mkdir directory` | Create a directory |
| `mkdir -p a/b/c` | Create nested directories |
| `cp file.txt backup.txt` | Copy a file |
| `cp -r dir1 dir2` | Copy a directory recursively |
| `mv old.txt new.txt` | Rename or move a file |
| `rm file.txt` | Delete a file |
| `rmdir directory` | Remove an empty directory |
| `file filename` | Identify file type |
| `stat filename` | Display file metadata |

**Practical examples:**

```bash
mkdir -p ~/Cybersecurity/Linux/Commands
touch notes.txt
cp notes.txt notes_backup.txt
mv notes_backup.txt archive.txt
file /bin/bash
stat /etc/passwd
```

**Important:** Be careful with `rm`, especially recursive and forced deletion options. Verify the target before executing destructive commands.

---

## 2. Reading and Managing Files

| Command | Description |
|---|---|
| `cat file` | Display file contents |
| `less file` | Read large files interactively |
| `more file` | Display content page by page |
| `head file` | Display first 10 lines |
| `head -n 20 file` | Display first 20 lines |
| `tail file` | Display last 10 lines |
| `tail -f file` | Follow new log entries |
| `tail -n 50 file` | Display last 50 lines |
| `nl file` | Display lines with numbers |
| `wc -l file` | Count lines |
| `wc -w file` | Count words |
| `diff file1 file2` | Compare two files |

**Real-world SOC example:**

You want to monitor a Linux authentication log:

```bash
sudo tail -f /var/log/auth.log
```

You want to inspect the latest entries:

```bash
sudo tail -n 100 /var/log/auth.log
```

Note: Log locations vary between Linux distributions. Some systems use `/var/log/secure`, while others rely primarily on systemd journal.

---

## 3. Searching and Text Processing

These commands are particularly useful when investigating logs.

### 3.1 Searching

| Command | Description |
|---|---|
| `grep "text" file` | Search for a string |
| `grep -i "text" file` | Case-insensitive search |
| `grep -n "text" file` | Display matching line numbers |
| `grep -r "text" directory` | Search recursively |
| `grep -v "text" file` | Display non-matching lines |
| `grep -E "pattern" file` | Use extended regular expressions |
| `find /path -name "*.log"` | Find files by name |
| `find /path -type f` | Find regular files |
| `locate filename` | Search indexed file locations |
| `which command` | Find an executable in PATH |
| `whereis command` | Locate binary, source and manual |

**Practical examples:**

Search for authentication failures:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

Find all log files:

```bash
find /var/log -type f -name "*.log"
```

Search for SSH-related entries:

```bash
sudo grep -i "sshd" /var/log/auth.log
```

### 3.2 Text Processing

| Command | Description |
|---|---|
| `sort file` | Sort lines |
| `sort -n file` | Sort numerically |
| `uniq file` | Remove adjacent duplicate lines |
| `uniq -c` | Count adjacent repeated lines |
| `cut -d: -f1 file` | Extract a field |
| `awk '{print $1}' file` | Extract the first column |
| `sed 's/old/new/g' file` | Replace text in output |
| `tr 'a-z' 'A-Z'` | Convert lowercase to uppercase |
| `tee file` | Display and write output |
| `xargs` | Build commands from standard input |

**Practical example:**

Count occurrences of authentication failure messages:

```bash
grep -i "failed password" /var/log/auth.log | wc -l
```

Extract usernames from a colon-separated file:

```bash
cut -d: -f1 /etc/passwd
```

---

## 4. User and Permission Management

### 4.1 User Information

| Command | Description |
|---|---|
| `whoami` | Display current username |
| `id` | Display user and group IDs |
| `who` | Display logged-in users |
| `w` | Display active sessions and activity |
| `last` | Display login history |
| `groups` | Display user's groups |
| `getent passwd` | Retrieve account information |
| `getent group` | Retrieve group information |

**Examples:**

```bash
whoami
id
who
w
last
```

### 4.2 Permissions

| Command | Description |
|---|---|
| `chmod` | Change file permissions |
| `chown` | Change file ownership |
| `chgrp` | Change group ownership |
| `umask` | Display or change default permission mask |
| `getfacl` | Display Access Control Lists |
| `setfacl` | Modify Access Control Lists |

**Examples:**

```bash
ls -l file.txt
chmod 644 file.txt
chmod 755 script.sh
sudo chown user:group file.txt
```

**Understanding Linux permissions:**

| Permission | Numeric Value | Meaning |
|---|---:|---|
| Read (r) | 4 | Read file contents |
| Write (w) | 2 | Modify file contents |
| Execute (x) | 1 | Execute file or access directory |

Example:

```text
-rwxr-xr--
```

- Owner: Read, Write, Execute.
- Group: Read, Execute.
- Others: Read only.

---

## 5. Process and System Monitoring

### 5.1 Process Management

| Command | Description |
|---|---|
| `ps` | Display process information |
| `ps aux` | Display detailed running processes |
| `ps -ef` | Display processes in full format |
| `top` | Monitor processes in real time |
| `htop` | Interactive process monitoring |
| `pgrep name` | Find process IDs by name |
| `pstree` | Display process hierarchy |
| `jobs` | Display shell background jobs |
| `kill PID` | Send a signal to a process |
| `kill -TERM PID` | Request graceful termination |
| `kill -STOP PID` | Suspend a process |
| `kill -CONT PID` | Resume a stopped process |

**Practical examples:**

```bash
ps aux
top
pgrep ssh
pstree
```

Inspect a particular process:

```bash
ps -p 1234 -o pid,ppid,user,%cpu,%mem,cmd
```

**Cybersecurity relevance:**

During an incident investigation, process information helps identify:

- Unexpected processes.
- Unusual parent-child process relationships.
- Processes running under privileged accounts.
- Unexpected resource consumption.

### 5.2 System Information

| Command | Description |
|---|---|
| `uname -a` | Display kernel and system information |
| `hostname` | Display system hostname |
| `hostnamectl` | Display hostname and OS information |
| `uptime` | Display system uptime and load |
| `date` | Display current date and time |
| `timedatectl` | Display time and timezone settings |
| `free -h` | Display RAM usage |
| `lscpu` | Display CPU information |
| `lsmem` | Display memory information |
| `lspci` | Display PCI devices |
| `lsusb` | Display USB devices |

**Examples:**

```bash
uname -a
hostnamectl
uptime
free -h
lscpu
```

---

## 6. Networking Commands

Networking knowledge is essential for SOC analysts, system administrators and security engineers.

### 6.1 Network Configuration

| Command | Description |
|---|---|
| `ip addr` | Display IP addresses |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ip neigh` | Display neighbor table |
| `hostname -I` | Display assigned IP addresses |
| `nmcli` | Manage NetworkManager connections |
| `resolvectl status` | Display DNS resolver configuration |

**Examples:**

```bash
ip addr
ip route
ip link
hostname -I
```

### 6.2 Network Troubleshooting

| Command | Description |
|---|---|
| `ping` | Test network reachability |
| `traceroute` | Display network path |
| `tracepath` | Trace network path |
| `ss -tulnp` | Display listening sockets and processes |
| `netstat` | Display network connections (legacy tool) |
| `curl` | Transfer data using URLs |
| `wget` | Retrieve files from the web |
| `dig` | Perform DNS queries |
| `nslookup` | Query DNS information |
| `host` | Perform DNS lookups |

**Examples:**

```bash
ping -c 4 8.8.8.8
ip route
ss -tulnp
dig example.com
curl -I https://example.com
```

### 6.3 Network Investigation

Display listening TCP and UDP sockets:

```bash
sudo ss -tulnp
```

Check which process is listening on a particular port:

```bash
sudo ss -tulnp | grep ':22'
```

Inspect DNS resolution:

```bash
dig example.com
```

**SOC relevance:**

These commands help investigate:

- Unexpected listening services.
- Network connectivity problems.
- DNS resolution anomalies.
- Suspicious or unauthorized services.
- Unexpected network configurations.

---

## 7. Linux Logs and Systemd

This section is particularly important for SOC and Incident Response.

### 7.1 System Logs

| Command | Description |
|---|---|
| `journalctl` | Display systemd journal logs |
| `journalctl -xe` | Display recent journal messages with explanations |
| `journalctl -b` | Display logs from current boot |
| `journalctl -u ssh` | Display SSH service logs |
| `journalctl -p err` | Display error-level messages |
| `dmesg` | Display kernel messages |
| `logger "message"` | Write a message to system logging |

**Examples:**

```bash
sudo journalctl -b
sudo journalctl -u ssh
sudo journalctl -p warning
sudo dmesg
```

Follow SSH service logs:

```bash
sudo journalctl -u ssh -f
```

### 7.2 Important Linux Log Locations

| Location | Purpose |
|---|---|
| `/var/log/auth.log` | Authentication and authorization events on Debian-based systems |
| `/var/log/secure` | Authentication events on many RHEL-based systems |
| `/var/log/syslog` | General system messages on Debian-based systems |
| `/var/log/messages` | General system messages on many RHEL-based systems |
| `/var/log/kern.log` | Kernel messages on systems that maintain this file |
| `/var/log/dpkg.log` | Package management activity on Debian-based systems |
| `/var/log/apt/` | APT package management logs |
| `/var/log/audit/` | Linux Audit logs, when configured |

**Important:** Not every distribution uses every file. Always verify the logging configuration of the investigated machine.

---

## 8. Disk and Storage Management

| Command | Description |
|---|---|
| `df -h` | Display filesystem disk usage |
| `du -sh directory` | Display directory size |
| `du -ah` | Display file and directory sizes |
| `lsblk` | Display block devices |
| `blkid` | Display filesystem identifiers |
| `mount` | Display or mount filesystems |
| `findmnt` | Display mounted filesystems |
| `fdisk -l` | Display disk partition information |
| `free -h` | Display memory usage |

**Examples:**

```bash
df -h
du -sh /var/log
lsblk
findmnt
```

**Real-world scenario:**

A Linux server reports that its disk is almost full.

You can investigate using:

```bash
df -h
sudo du -sh /var/log/*
```

This helps identify whether log files or other directories are consuming significant storage.

---

## 9. Package Management

### Debian / Ubuntu / Kali Linux

| Command | Description |
|---|---|
| `sudo apt update` | Refresh package indexes |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install package` | Install a package |
| `sudo apt remove package` | Remove a package |
| `apt search package` | Search for packages |
| `apt show package` | Display package information |
| `dpkg -l` | List installed packages |
| `dpkg -S filename` | Identify the package owning a file |

### RHEL / Fedora

| Command | Description |
|---|---|
| `sudo dnf check-update` | Check available updates |
| `sudo dnf install package` | Install a package |
| `sudo dnf remove package` | Remove a package |
| `dnf search package` | Search packages |
| `rpm -qa` | List installed RPM packages |

**Examples:**

```bash
sudo apt update
apt search wireshark
apt show wireshark
dpkg -l
```

---

## 10. SSH and Remote Administration

| Command | Description |
|---|---|
| `ssh user@host` | Connect to a remote Linux system |
| `ssh -p PORT user@host` | Connect using a custom port |
| `scp file user@host:/path` | Copy a file over SSH |
| `sftp user@host` | Start an SFTP session |
| `ssh-keygen` | Generate SSH key pairs |
| `ssh-add` | Add private keys to an authentication agent |
| `ssh-keygen -l -f key.pub` | Display public key fingerprint |

**Examples:**

```bash
ssh user@192.168.1.10
ssh-keygen -t ed25519
```

**Security considerations:**

- Protect private SSH keys.
- Avoid sharing private keys.
- Use appropriate file permissions.
- Review SSH authentication logs.
- Prefer key-based authentication where appropriate.

---

## 11. Archives and Compression

| Command | Description |
|---|---|
| `tar -cf archive.tar directory/` | Create a TAR archive |
| `tar -xf archive.tar` | Extract a TAR archive |
| `tar -czf archive.tar.gz directory/` | Create a compressed archive |
| `tar -xzf archive.tar.gz` | Extract a compressed archive |
| `gzip file` | Compress a file |
| `gunzip file.gz` | Decompress a GZIP file |
| `zip archive.zip file` | Create a ZIP archive |
| `unzip archive.zip` | Extract ZIP archive |

**Examples:**

```bash
tar -czf logs.tar.gz /var/log
tar -tzf logs.tar.gz
```

---

## 12. Hashing and File Integrity

Hashing is useful in cybersecurity investigations and file integrity verification.

| Command | Description |
|---|---|
| `md5sum file` | Calculate MD5 hash |
| `sha1sum file` | Calculate SHA-1 hash |
| `sha256sum file` | Calculate SHA-256 hash |
| `sha512sum file` | Calculate SHA-512 hash |

**Examples:**

```bash
sha256sum suspicious_file
sha512sum important_file
```

**Practical cybersecurity use cases:**

- Verify file integrity.
- Compare files against known hashes.
- Record evidence during an investigation.
- Identify whether two files have identical content.

**Note:** Prefer SHA-256 or stronger modern hash algorithms for integrity verification. MD5 and SHA-1 are not suitable for security-sensitive collision-resistant applications.

---

## 13. Useful Shell Operators

| Operator | Purpose |
|---|---|
| `\|` | Pipe output into another command |
| `>` | Redirect output and overwrite a file |
| `>>` | Append output to a file |
| `2>` | Redirect standard error |
| `2>&1` | Redirect standard error to standard output |
| `&&` | Execute the next command if the previous succeeds |
| `||` | Execute the next command if the previous fails |
| `;` | Execute commands sequentially |
| `*` | Wildcard matching |
| `Ctrl + C` | Interrupt the foreground process |
| `Ctrl + Z` | Suspend the foreground process |

**Examples:**

```bash
ps aux | grep ssh
ls -lah > directory.txt
date >> activity.log
mkdir test && cd test
```

---

## 14. Getting Help

Professional Linux users regularly consult built-in documentation.

| Command | Description |
|---|---|
| `man command` | Open the manual page |
| `command --help` | Display command-line help |
| `info command` | Open GNU Info documentation |
| `whatis command` | Display a short command description |
| `apropos keyword` | Search manual page descriptions |
| `type command` | Identify command type |
| `history` | Display command history |

**Examples:**

```bash
man grep
grep --help
whatis chmod
apropos network
history
```

---

## 15. Practical SOC Investigation Examples

### Scenario 1: Investigating Authentication Failures

Objective: Identify failed authentication events.

```bash
sudo grep -i "failed password" /var/log/auth.log
```

Count matching events:

```bash
sudo grep -ic "failed password" /var/log/auth.log
```

### Scenario 2: Checking Active Network Services

Objective: Identify listening services.

```bash
sudo ss -tulnp
```

### Scenario 3: Investigating Running Processes

Objective: Review active
