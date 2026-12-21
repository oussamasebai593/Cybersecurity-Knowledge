# Windows PowerShell Commands — SOC Analyst Reference

A practical PowerShell command reference for Windows system administration, security monitoring, SOC L1 investigations, and basic incident response.

> **Purpose:** Use PowerShell to inspect Windows systems, investigate suspicious activity, collect evidence, and understand endpoint behavior.
>
> **Important:** These commands are intended for authorized systems and defensive investigations. Some commands require Administrator privileges. Prefer read-only inspection before making changes.

---

# 1. Understanding PowerShell

PowerShell is a command-line shell and scripting language developed by Microsoft.

Unlike traditional Command Prompt, PowerShell works primarily with structured .NET objects rather than plain text.

This makes it useful for:

- System administration.
- Security monitoring.
- Windows Event Log analysis.
- Process and service investigation.
- Network diagnostics.
- Incident response.
- Automation.

## 1.1 Important Concepts

| Concept | Meaning |
|---|---|
| Cmdlet | A PowerShell command, usually written as Verb-Noun |
| Object | Structured data returned by PowerShell |
| Pipeline `\|` | Sends objects from one command to another |
| Parameter | An option that changes a command's behavior |
| Variable `$` | Stores a value |
| Script `.ps1` | A file containing PowerShell instructions |
| Module | A package containing commands and functionality |
| Provider | Exposes data sources such as the Registry or filesystem |

Example:

```powershell
Get-Process
```

This returns process objects, not just text.

You can select specific properties:

```powershell
Get-Process | Select-Object Name, Id, CPU
```

You can filter results:

```powershell
Get-Process | Where-Object { $_.CPU -gt 10 }
```

You can sort results:

```powershell
Get-Process | Sort-Object CPU -Descending
```

## 1.2 Getting Help

| Command | Purpose |
|---|---|
| `Get-Help Get-Process` | Display command documentation |
| `Get-Help Get-Process -Examples` | Show examples |
| `Get-Help Get-Process -Full` | Display detailed help |
| `Get-Command` | List available commands |
| `Get-Command *Event*` | Find commands related to events |
| `Get-Member` | Inspect object properties and methods |
| `Update-Help` | Update locally installed help content |

Example:

```powershell
Get-Process | Get-Member
```

This helps you discover which properties are available for a process object.

---

# 2. Basic System Information

During an investigation, first understand the machine being examined.

| Command | Purpose |
|---|---|
| `hostname` | Display computer name |
| `whoami` | Display current user |
| `whoami /all` | Display user, groups, and privileges |
| `Get-ComputerInfo` | Display detailed system information |
| `Get-Date` | Display current date and time |
| `Get-TimeZone` | Display configured time zone |
| `Get-CimInstance Win32_OperatingSystem` | Display operating system information |
| `Get-CimInstance Win32_ComputerSystem` | Display computer and domain information |
| `Get-CimInstance Win32_BIOS` | Display BIOS information |
| `systeminfo` | Display system configuration summary |

### Examples

Get the computer name:

```powershell
$env:COMPUTERNAME
```

Get the current user:

```powershell
$env:USERNAME
```

Display OS information:

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object Caption, Version, BuildNumber, LastBootUpTime
```

Display computer and domain information:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, Manufacturer, Model
```

**SOC use case:** Record the hostname, operating system version, current user, and time information before interpreting collected events.

---

# 3. User and Account Investigation

Understanding account activity is essential for authentication investigations.

## 3.1 Current User and Privileges

```powershell
whoami
```

Display all group memberships and privileges:

```powershell
whoami /all
```

Display the current user's security identifier:

```powershell
whoami /user
```

Display local user accounts:

```powershell
Get-LocalUser
```

Display selected account properties:

```powershell
Get-LocalUser |
Select-Object Name, Enabled, LastLogon, PasswordRequired
```

Display local groups:

```powershell
Get-LocalGroup
```

Display members of a local group:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Display the current account's group memberships:

```powershell
whoami /groups
```

## 3.2 Account Investigation Questions

When investigating an unfamiliar account, ask:

- Is the account expected?
- Is it enabled?
- Is it a local or domain account?
- Does it belong to a privileged group?
- When did it last log on, if that information is available?
- Are there corresponding account creation events?
- Are there unusual authentication events?

Useful Event IDs:

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | Account created |
| 4722 | Account enabled |
| 4725 | Account disabled |
| 4732 | Member added to a local security group |
| 4740 | Account locked out |

See `Event-IDs.md` for more details.

---

# 4. Process Investigation

Process analysis is one of the most important activities in endpoint security investigations.

A process is a running instance of a program.

## 4.1 List Running Processes

```powershell
Get-Process
```

Display selected properties:

```powershell
Get-Process |
Select-Object Name, Id, CPU, StartTime
```

Find a specific process:

```powershell
Get-Process -Name notepad
```

Search for processes by name:

```powershell
Get-Process |
Where-Object { $_.ProcessName -like "*chrome*" }
```

Sort processes by CPU usage:

```powershell
Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 10 Name, Id, CPU
```

Sort processes by memory usage:

```powershell
Get-Process |
Sort-Object WorkingSet64 -Descending |
Select-Object -First 10 Name, Id,
@{Name="MemoryMB"; Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}}
```

## 4.2 Get Process Details

```powershell
Get-Process -Id 1234
```

Replace `1234` with the actual process ID.

Get process executable information using CIM:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

Search for a specific process:

```powershell
Get-CimInstance Win32_Process |
Where-Object { $_.Name -eq "powershell.exe" } |
Select-Object ProcessId, ParentProcessId, ExecutablePath, CommandLine
```

**Important:** Some properties, such as executable paths and command lines, may not be accessible without sufficient permissions.

## 4.3 Parent and Child Process Analysis

Parent-child relationships help reconstruct process execution.

```powershell
Get-CimInstance Win32_Process |
Select-Object Name, ProcessId, ParentProcessId
```

Example investigation questions:

- Which process started the suspicious process?
- Which user was associated with the process?
- What was its command line?
- Was the parent process expected?
- Did the process create network connections?
- Are there related file or registry events?

A process name alone is not enough to determine whether a process is malicious.

---

# 5. Windows Services Investigation

Windows services are background components that provide operating-system and application functionality.

## 5.1 List Services

```powershell
Get-Service
```

Display running services:

```powershell
Get-Service | Where-Object { $_.Status -eq "Running" }
```

Display stopped services:

```powershell
Get-Service | Where-Object { $_.Status -eq "Stopped" }
```

Search for a service:

```powershell
Get-Service -Name Spooler
```

Display service details:

```powershell
Get-CimInstance Win32_Service |
Select-Object Name, DisplayName, State, StartMode, StartName, PathName
```

Find automatically started services:

```powershell
Get-CimInstance Win32_Service |
Where-Object { $_.StartMode -eq "Auto" } |
Select-Object Name, State, StartName, PathName
```

## 5.2 Investigating an Unknown Service

Inspect:

- Service name.
- Display name.
- Executable path.
- Service account.
- Startup type.
- Installation timestamp, if available.
- Whether the service is expected.

Useful Event IDs:

| Event ID | Meaning |
|---|---|
| 4697 | A service was installed in the Security log, when auditing is configured |
| 7034 | A service terminated unexpectedly |
| 7036 | A service changed state |
| 7040 | Service startup type changed |
| 7045 | A service was installed in the System log |

**Important:** The presence of an unfamiliar service is an investigation lead, not proof of malicious activity.

---

# 6. Windows Event Log Analysis

Windows Event Logs are essential for SOC investigations.

PowerShell provides the `Get-WinEvent` cmdlet to query them.

## 6.1 List Available Event Logs

```powershell
Get-WinEvent -ListLog *
```

Display important logs:

```powershell
Get-WinEvent -ListLog Security, System, Application
```

## 6.2 Read Recent Events

Read the latest Security events:

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

Read the latest System events:

```powershell
Get-WinEvent -LogName System -MaxEvents 20
```

Read the latest Application events:

```powershell
Get-WinEvent -LogName Application -MaxEvents 20
```

## 6.3 Filter by Event ID

Successful logons:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20
```

Failed logons:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 20
```

Account creation:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4720
} -MaxEvents 20
```

Process creation:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 20
```

## 6.4 Filter Events by Time

Example: Read Security events generated during a selected time interval.

```powershell
$StartTime = Get-Date "2026-12-20 08:00"
$EndTime   = Get-Date "2026-12-20 18:00"

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    StartTime = $StartTime
    EndTime = $EndTime
}
```

Replace the dates with the investigation time window.

## 6.5 Display Useful Event Fields

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 10 |
Select-Object TimeCreated, Id, MachineName, ProviderName, Message |
Format-List
```

## 6.6 Search Event Messages

```powershell
Get-WinEvent -LogName Security -MaxEvents 1000 |
Where-Object { $_.Message -match "Administrator" }
```

This method retrieves events before filtering them. For large logs, prefer `-FilterHashtable` or `-FilterXml` when possible.

## 6.7 Read Sysmon Events

Sysmon channel:

`Microsoft-Windows-Sysmon/Operational`

Read process creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 20
```

Read network connection events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 3
} -MaxEvents 20
```

Read file creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 11
} -MaxEvents 20
```

## 6.8 Read PowerShell Operational Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 20
```

Event ID 4104 can contain recorded script-block content when Script Block Logging is enabled.

---

# 7. Network Investigation

PowerShell can help identify active connections, listening ports, and network configuration.

## 7.1 Network Configuration

```powershell
ipconfig
```

Display detailed configuration:

```powershell
ipconfig /all
```

Display IP configuration using PowerShell:

```powershell
Get-NetIPConfiguration
```

Display network adapters:

```powershell
Get-NetAdapter
```

Display IP addresses:

```powershell
Get-NetIPAddress
```

Display routing information:

```powershell
Get-NetRoute
```

## 7.2 Active Network Connections

```powershell
Get-NetTCPConnection
```

Display established connections:

```powershell
Get-NetTCPConnection -State Established
```

Display listening ports:

```powershell
Get-NetTCPConnection -State Listen
```

Display selected connection fields:

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

## 7.3 Identify the Process Behind a Connection

```powershell
$Connections = Get-NetTCPConnection -State Established

$Connections | ForEach-Object {
    $Process = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        LocalAddress  = $_.LocalAddress
        LocalPort     = $_.LocalPort
        RemoteAddress = $_.RemoteAddress
        RemotePort    = $_.RemotePort
        ProcessId     = $_.OwningProcess
        ProcessName   = $Process.ProcessName
    }
}
```

This helps associate a TCP connection with a local process.

**Important:** A connection to an unfamiliar IP address is not automatically malicious. Investigate the process, destination, timing, business context, and related telemetry.

## 7.4 Test Network Connectivity

Test whether a host is reachable:

```powershell
Test-Connection -ComputerName 8.8.8.8 -Count 4
```

Test a TCP port:

```powershell
Test-NetConnection -ComputerName example.com -Port 443
```

Display DNS information:

```powershell
Resolve-DnsName example.com
```

Display DNS cache:

```powershell
Get-DnsClientCache
```

---

# 8. File and Directory Investigation

File investigation is useful when examining unfamiliar executables, scripts, and recently modified files.

## 8.1 List Files

```powershell
Get-ChildItem
```

List files recursively:

```powershell
Get-ChildItem -Path C:\Users -Recurse -File -ErrorAction SilentlyContinue
```

Display hidden files:

```powershell
Get-ChildItem -Force
```

Search for PowerShell scripts:

```powershell
Get-ChildItem -Path C:\Users -Filter *.ps1 -Recurse -ErrorAction SilentlyContinue
```

## 8.2 File Information

```powershell
Get-Item "C:\Path\To\File.exe" |
Select-Object Name, FullName, Length, CreationTime, LastWriteTime
```

Display file metadata:

```powershell
Get-Item "C:\Path\To\File.exe" |
Format-List *
```

## 8.3 Calculate File Hashes

SHA256:

```powershell
Get-FileHash "C:\Path\To\File.exe" -Algorithm SHA256
```

SHA1:

```powershell
Get-FileHash "C:\Path\To\File.exe" -Algorithm SHA1
```

MD5:

```powershell
Get-FileHash "C:\Path\To\File.exe" -Algorithm MD5
```

**SOC importance:** Hashes help identify files and compare them with trusted reference data or threat intelligence.

A matching hash is useful evidence, but a hash alone does not establish the full context or safety of a file.

## 8.4 Check Digital Signatures

```powershell
Get-AuthenticodeSignature "C:\Path\To\File.exe"
```

Display signature details:

```powershell
Get-AuthenticodeSignature "C:\Path\To\File.exe" |
Format-List *
```

Review:

- Status.
- SignerCertificate.
- Subject.
- Issuer.
- Validity information.

A valid signature does not automatically mean a program is safe. An unsigned file is not automatically malicious.

---

# 9. Registry Investigation

The Windows Registry stores configuration information for the operating system, applications, users, and services.

PowerShell provides the Registry provider.

## 9.1 Navigate the Registry

List Registry drives:

```powershell
Get-PSDrive
```

List a Registry path:

```powershell
Get-ChildItem HKLM:\SOFTWARE
```

Read a Registry key:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion"
```

Read a specific value:

```powershell
Get-ItemPropertyValue `
-Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion" `
-Name ProductName
```

## 9.2 Inspect Startup Configuration

Read the current user's Run key:

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Read the machine-wide Run key:

```powershell
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
```

These locations can contain legitimate startup applications. Investigate unfamiliar entries by checking their executable paths, signatures, hashes, and related activity.

**Caution:** Reading Registry data is different from modifying it. Do not change or delete entries during evidence collection unless you have an approved response procedure.

---

# 10. Scheduled Tasks Investigation

Scheduled tasks allow Windows and applications to execute operations automatically.

## 10.1 List Scheduled Tasks

```powershell
Get-ScheduledTask
```

Display task names and states:

```powershell
Get-ScheduledTask |
Select-Object TaskName, TaskPath, State
```

Find tasks that are ready to run:

```powershell
Get-ScheduledTask |
Where-Object { $_.State -eq "Ready" }
```

Display task actions:

```powershell
Get-ScheduledTask |
ForEach-Object {
    $Task = $_

    foreach ($Action in $Task.Actions) {
        [PSCustomObject]@{
            TaskName = $Task.TaskName
            TaskPath = $Task.TaskPath
            Execute  = $Action.Execute
            Arguments = $Action.Arguments
        }
    }
}
```

## 10.2 Investigate an Unknown Task

Check:

- Task name and path.
- Task author, where available.
- Trigger and schedule.
- Executable path.
- Command-line arguments.
- Account used to run the task.
- Whether the task is expected.

Do not assume every unfamiliar scheduled task is malicious.

---

# 11. Windows Defender and Security Status

On systems where Microsoft Defender Antivirus is available, PowerShell can display its status.

## 11.1 Defender Status

```powershell
Get-MpComputerStatus
```

Display selected properties:

```powershell
Get-MpComputerStatus |
Select-Object AntivirusEnabled,
RealTimeProtectionEnabled,
AntivirusSignatureLastUpdated,
QuickScanEndTime,
FullScanEndTime
```

## 11.2 Defender Preferences

```powershell
Get-MpPreference
```

This can help inspect configured Defender preferences.

## 11.3 Defender Threat Detection History

```powershell
Get-MpThreat
```

Display threat detection details:

```powershell
Get-MpThreatDetection
```

These commands depend on Defender availability, configuration, and permissions.

**SOC use case:** Review whether Defender is enabled, when its signatures were updated, and whether detections were recorded.

Do not disable antivirus or modify protection settings as part of routine investigation.

---

# 12. Windows Firewall Investigation

Windows Firewall helps control network traffic.

## 12.1 Display Firewall Profiles

```powershell
Get-NetFirewallProfile
```

Display selected properties:

```powershell
Get-NetFirewallProfile |
Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

## 12.2 List Firewall Rules

```powershell
Get-NetFirewallRule
```

Display enabled rules:

```powershell
Get-NetFirewallRule |
Where-Object { $_.Enabled -eq "True" }
```

Display selected fields:

```powershell
Get-NetFirewallRule |
Select-Object DisplayName, Enabled, Direction, Action, Profile
```

## 12.3 Investigate a Specific Rule

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*"
```

Inspect associated port filters:

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*" |
Get-NetFirewallPortFilter
```

**SOC use case:** Understand which firewall profiles are enabled and investigate unexpected rule changes.

---

# 13. System Activity and Boot Investigation

These commands help reconstruct system availability and shutdown activity.

Display the last boot time:

```powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

Display uptime:

```powershell
$BootTime = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
(Get-Date) - $BootTime
```

Read recent shutdown and startup events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Id = 6005, 6006, 6008, 1074
} -MaxEvents 50
```

Useful Event IDs:

| Event ID | Meaning |
|---|---|
| 6005 | Event Log service started |
| 6006 | Event Log service stopped |
| 6008 | Previous shutdown was unexpected |
| 1074 | Shutdown or restart initiated by a process or user |
| 41 | Unexpected system reboot recorded by Kernel-Power |

These events provide context, but they do not always identify the root cause of a shutdown.

---

# 14. Evidence Collection and Export

A SOC analyst should document findings and preserve relevant information.

## 14.1 Create an Investigation Directory

```powershell
$CasePath = "C:\SOC\Case-001"

New-Item -Path $CasePath -ItemType Directory -Force
```

Use a case-specific directory on an approved evidence location.

## 14.2 Export Process Information

```powershell
Get-CimInstance Win32_Process |
Select-Object Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine |
Export-Csv "$CasePath\processes.csv" -NoTypeInformation
```

## 14.3 Export Network Connections

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess |
Export-Csv "$CasePath\network-connections.csv" -NoTypeInformation
```

## 14.4 Export Running Services

```powershell
Get-CimInstance Win32_Service |
Select-Object Name, DisplayName, State, StartMode, StartName, PathName |
Export-Csv "$CasePath\services.csv" -NoTypeInformation
```

## 14.5 Export Security Events

```powershell
wevtutil epl Security "$CasePath\Security.evtx"
```

Export System events:

```powershell
wevtutil epl System "$CasePath\System.evtx"
```

## 14.6 Calculate Evidence Hashes

```powershell
Get-ChildItem $CasePath -File |
Get-FileHash -Algorithm SHA256 |
Export-Csv "$CasePath\evidence-hashes.csv" -NoTypeInformation
```

**Evidence handling principles:**

- Record the hostname and collection time.
- Preserve original event exports.
- Record the commands used.
- Restrict access to collected data.
- Store evidence in an approved location.
- Calculate hashes where appropriate.
- Do not claim that a simple export is a complete forensic acquisition.

---

# 15. PowerShell Filtering and Data Processing

These commands help transform raw information into useful investigation results.

## 15.1 Where-Object

Filter processes:

```powershell
Get-Process |
Where-Object { $_.CPU -gt 5 }
```

Filter services:

```powershell
Get-Service |
Where-Object { $_.Status -eq "Running" }
```

Filter network connections:

```powershell
Get-NetTCPConnection |
Where-Object { $_.State -eq "Established" }
```

## 15.2 Select-Object

Select specific properties:

```powershell
Get-Process |
Select-Object Name, Id, CPU
```

Select the first ten results:

```powershell
Get-Process |
Select-Object -First 10
```

## 15.3 Sort-Object

Sort by process name:

```powershell
Get-Process | Sort-Object Name
```

Sort by CPU:

```powershell
Get-Process | Sort-Object CPU -Descending
```

## 15.4 Group-Object

Count processes by name:

```powershell
Get-Process | Group-Object ProcessName
```

Count services by status:

```powershell
Get-Service | Group-Object Status
```

## 15.5 Measure-Object

Count running processes:

```powershell
Get-Process | Measure-Object
```

Calculate average CPU value:

```powershell
Get-Process | Measure-Object CPU -Average
```

## 15.6 Export-CSV

```powershell
Get-Process |
Select-Object Name, Id, CPU |
Export-Csv "processes.csv" -NoTypeInformation
```

## 15.7 ConvertTo-Json

```powershell
Get-Process |
Select-Object Name, Id, CPU |
ConvertTo-Json -Depth 3
```

JSON is useful when transferring structured data to another analysis tool.

---

# 16. Useful PowerShell Variables and Operators

| Syntax | Meaning |
|---|---|
| `$name` | Variable |
| `$env:USERNAME` | Environment variable |
| `$_` | Current pipeline object |
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-like` | Wildcard matching |
| `-match` | Regular expression matching |
| `-and` | Logical AND |
| `-or` | Logical OR |
| `-not` | Logical NOT |

Example:

```powershell
$Processes = Get-Process

$Processes |
Where-Object {
    $_.ProcessName -like "*chrome*" -and $_.CPU -gt 1
}
```

This stores the process list and filters it using two conditions.

---

# 17. Useful SOC Investigation Workflows

## Scenario 1 — Investigating a Suspicious Process

Objective: Understand a process that requires investigation.

Suggested workflow:

1. Identify the process name and PID.
2. Retrieve its executable path and command line.
3. Identify its parent process.
4. Identify the associated user where possible.
5. Calculate the executable's SHA256 hash.
6. Check its digital signature.
7. Review related network connections.
8. Search Windows and Sysmon logs for related events.
9. Document findings.

Useful commands:

```powershell
Get-Process
```

```powershell
Get-CimInstance Win32_Process
```

```powershell
Get-FileHash "C:\Path\To\File.exe" -Algorithm SHA256
```

```powershell
Get-AuthenticodeSignature "C:\Path\To\File.exe"
```

## Scenario 2 — Investigating Failed Logons

Objective: Understand repeated authentication failures.

Suggested workflow:

1. Query Event ID 4625.
2. Identify the target account.
3. Review source IP and workstation information.
4. Compare timestamps.
5. Check for subsequent Event ID 4624.
6. Review account lockout events (4740).
7. Determine whether the activity is expected.

Useful command:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 100
```

## Scenario 3 — Investigating an Unknown Service

Objective: Determine whether an unfamiliar service requires escalation.

Suggested workflow:

1. List installed services.
2. Identify the service executable path.
3. Review the service account.
4. Check its startup type.
5. Verify the executable's signature and hash.
6. Review Event ID 7045.
7. Compare the installation with approved changes.

Useful command:

```powershell
Get-CimInstance Win32_Service |
Select-Object Name, State, StartMode, StartName, PathName
```

## Scenario 4 — Investigating an Unusual Network Connection

Objective: Identify which process owns a network connection.

Suggested workflow:

1. List established TCP connections.
2. Identify the remote IP and port.
3. Retrieve the owning process ID.
4. Identify the process name and executable path.
5. Check its digital signature.
6. Review Sysmon Event ID 3 if available.
7. Correlate with DNS and process creation events.
8. Document the result.

Useful commands:

```powershell
Get-NetTCPConnection -State Established
```

```powershell
Get-Process -Id 1234
```

Replace `1234` with the actual owning process ID.

---

# 18. Common Mistakes Made by Junior Analysts

1. Copying commands without understanding their output.
2. Treating every unfamiliar process as malicious.
3. Assuming a valid digital signature guarantees safety.
4. Ignoring parent-child process relationships.
5. Confusing a listening port with an established connection.
6. Ignoring timestamps and time zones.
7. Using broad searches on large event logs without filtering.
8. Assuming every Windows system has identical audit policies.
9. Forgetting that some commands require Administrator permissions.
10. Modifying the system before collecting relevant evidence.
11. Treating a hash as proof of maliciousness.
12. Reaching conclusions without correlating multiple data sources.

---

# 19. Official Documentation

Use official documentation to verify command syntax and behavior.

- PowerShell Documentation:
  https://learn.microsoft.com/en-us/powershell/

- PowerShell Get-Help:
  https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help

- Get-WinEvent:
  https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent

- Get-Process:
  https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process

- Get-NetTCPConnection:
  https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection

- Get-FileHash:
  https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash

- Microsoft Defender PowerShell:
  https://learn.microsoft.com/en-us/powershell/module/defender/

- Sysinternals:
  https://learn.microsoft.com/en-us/sysinternals/

---

# 20. Personal Learning Checklist

Use this checklist to track your practical progress.

## PowerShell Fundamentals

- [ ] Understand Cmdlets.
- [ ] Understand objects and the pipeline.
- [ ] Use Get-Help.
- [ ] Use Get-Command.
- [ ] Use Get-Member.
- [ ] Understand variables and basic operators.
- [ ] Filter data with Where-Object.
- [ ] Select properties with Select-Object.
- [ ] Sort data with Sort-Object.
- [ ] Export results to CSV.

## Windows Investigation

- [ ] Retrieve Windows system information.
- [ ] Investigate local accounts.
- [ ] Inspect group memberships.
- [ ] Analyze running processes.
- [ ] Inspect parent-child process relationships.
- [ ] Investigate Windows services.
- [ ] Query Security Event Logs.
- [ ] Query Sysmon events.
- [ ] Investigate PowerShell logs.
- [ ] Inspect active network connections.
- [ ] Identify the process behind a connection.
- [ ] Calculate SHA256 hashes.
- [ ] Check digital signatures.
- [ ] Inspect scheduled tasks.
- [ ] Review Defender status.
- [ ] Inspect Windows Firewall configuration.
- [ ] Export and document investigation evidence.

---

# 21. My Personal Notes

Use this section to record commands and findings from practical exercises.

## Command Notes

- Command:
- What does it do?
- What information does it return?
- When would I use it in a SOC investigation?
- What did I observe?

## Investigation Notes

- Case name:
- Hostname:
- Investigation objective:
- Commands used:
- Evidence collected:
- Findings:
- Conclusion:
- Lessons learned:

> **Final principle:** A SOC analyst should not memorize every PowerShell command. The important skill is knowing what information to collect, selecting the correct command, understanding its output, and connecting the findings to the investigation.
