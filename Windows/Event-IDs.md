# Windows Event IDs — SOC Analyst Reference

A practical reference for analyzing Windows Event Logs during SOC monitoring, incident investigation, and defensive threat hunting.

> **Important:** An Event ID is not proof of malicious activity by itself. Always correlate the event with its timestamp, hostname, account, process, source address, logon type, and surrounding events.

---

# 1. Understanding Windows Event Logs

Windows records system and security activities through the Windows Event Logging service.

The main event log categories are:

| Log | Purpose |
|---|---|
| Security | Authentication, account activity, privileges, and security events |
| System | Operating system, drivers, and service events |
| Application | Application errors and activity |
| Setup | Windows installation and update events |
| Microsoft-Windows-Sysmon/Operational | Detailed process, network, file, and registry telemetry |
| Microsoft-Windows-PowerShell/Operational | PowerShell operational events |

## Important Event Fields

When investigating an event, pay attention to:

- **Event ID:** Identifies the event type.
- **TimeCreated:** When the event was recorded.
- **Computer:** Hostname of the affected machine.
- **Provider:** Component that generated the event.
- **User / Account Name:** Account associated with the activity.
- **Process Name:** Executable involved, when available.
- **Source Network Address:** Remote IP address, when available.
- **Logon Type:** Type of authentication session.
- **Process ID:** Process associated with the event, when available.

---

# 2. Windows Security Event IDs

The Security log is one of the most important sources for SOC investigations.

## 2.1 Authentication and Logon Events

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 4624 | An account successfully logged on | Identify successful authentication |
| 4625 | An account failed to log on | Investigate repeated authentication failures |
| 4634 | An account logged off | Understand session termination |
| 4647 | User initiated logoff | Identify user-initiated logoff |
| 4648 | Logon attempted using explicit credentials | Investigate unusual credential use |
| 4672 | Special privileges assigned to a new logon | Review privileged sessions |
| 4778 | A session was reconnected to a Window Station | Investigate session reconnections |
| 4779 | A session was disconnected from a Window Station | Understand session disconnections |
| 4800 | Workstation locked | Context for user activity |
| 4801 | Workstation unlocked | Context for user activity |

### Important: Event ID 4624 — Successful Logon

This event records successful authentication.

Important fields:

- TargetUserName
- TargetDomainName
- LogonType
- IpAddress
- WorkstationName
- AuthenticationPackageName
- TargetLogonId

### Common Logon Types

| Logon Type | Description |
|---|---|
| 2 | Interactive logon, usually local |
| 3 | Network logon |
| 4 | Batch logon |
| 5 | Service logon |
| 7 | Unlock |
| 8 | NetworkCleartext |
| 9 | NewCredentials |
| 10 | RemoteInteractive, commonly RDP |
| 11 | CachedInteractive |

**SOC investigation example:**

An account normally used locally suddenly has a successful remote interactive logon.

Investigation steps:

1. Identify the account.
2. Check the source IP address.
3. Examine the logon time.
4. Review previous failed logons (4625).
5. Check subsequent privileged activity.
6. Correlate with process creation and network events.

A Logon Type 10 is not automatically malicious. It indicates a remote interactive session and must be evaluated in context.

## 2.2 Account Management Events

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 4720 | User account created | Identify unexpected account creation |
| 4722 | User account enabled | Review account activation |
| 4723 | Attempt to change an account password | Review password-change activity |
| 4724 | Attempt to reset an account password | Investigate password resets |
| 4725 | User account disabled | Review account deactivation |
| 4726 | User account deleted | Investigate account deletion |
| 4738 | User account changed | Identify modifications to account properties |
| 4740 | User account locked out | Investigate repeated authentication failures |
| 4767 | User account unlocked | Review account unlock activity |

### Event ID 4720 — User Account Created

Questions to ask:

- Who created the account?
- When was it created?
- Was the creation authorized?
- Was the account added to privileged groups?
- Did the account log on after creation?

### Event ID 4740 — Account Lockout

Useful investigation fields:

- TargetUserName
- CallerComputerName
- TimeCreated

Investigate whether the lockout is associated with a legitimate application, an outdated credential, or unusual authentication activity.

## 2.3 Group Membership and Privileges

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 4728 | Member added to a security-enabled global group | Review group membership changes |
| 4729 | Member removed from a global group | Review removal activity |
| 4732 | Member added to a security-enabled local group | Investigate local group changes |
| 4733 | Member removed from a local group | Review membership removal |
| 4756 | Member added to a universal security group | Review universal group changes |
| 4757 | Member removed from a universal security group | Review membership removal |

**Important investigation example:**

If an account is added to a privileged group:

1. Identify the account that performed the change.
2. Identify the account that was added.
3. Check whether the change was authorized.
4. Review subsequent logons.
5. Correlate with Event ID 4672 and other privileged activity.

Note: Event IDs 4728 and 4732 describe different group scopes. Do not treat them as interchangeable.

## 2.4 Process and Object Activity

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 4688 | A new process has been created | Investigate process execution |
| 4689 | A process has exited | Understand process lifecycle |
| 4656 | A handle to an object was requested | Investigate object access |
| 4663 | An attempt was made to access an object | Review file or object access |
| 4697 | A service was installed in the system | Investigate service installation |
| 4719 | System audit policy was changed | Review changes to auditing |
| 1102 | The audit log was cleared | Investigate log-clearing activity |

### Event ID 4688 — Process Creation

This is particularly useful for investigating suspicious process execution.

Important fields:

- NewProcessName
- CreatorProcessName
- ProcessId
- SubjectUserName
- CommandLine, if command-line auditing is enabled

**Example investigation:**

A process is launched from an unusual directory.

Questions:

- Which user started it?
- What was the parent process?
- What command-line arguments were recorded?
- Is the executable expected on this machine?
- Did the process create child processes?
- Were there related network connections?

Note: Command-line information may require additional audit policy configuration.

## 2.5 Remote Access and Authentication

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 4776 | The computer attempted to validate account credentials | Investigate credential validation |
| 4768 | A Kerberos authentication ticket (TGT) was requested | Review Kerberos authentication |
| 4769 | A Kerberos service ticket was requested | Investigate service-ticket activity |
| 4771 | Kerberos pre-authentication failed | Investigate authentication failures |
| 4772 | Kerberos authentication ticket request failed | Review Kerberos failures |

These events are particularly useful in Active Directory environments.

Do not interpret a single Kerberos failure as an incident. Consider the account, client machine, service, time, and surrounding authentication activity.

---

# 3. Windows System Event IDs

System events help identify operating-system, service, and infrastructure problems.

| Event ID | Provider / Source | Meaning |
|---|---|---|
| 6005 | EventLog | Event Log service started |
| 6006 | EventLog | Event Log service stopped |
| 6008 | EventLog | Previous system shutdown was unexpected |
| 6009 | EventLog | Operating system information at startup |
| 41 | Microsoft-Windows-Kernel-Power | System rebooted without a clean shutdown |
| 1074 | User32 | A process or user initiated shutdown or restart |
| 7034 | Service Control Manager | A service terminated unexpectedly |
| 7036 | Service Control Manager | A service entered a state such as running or stopped |
| 7040 | Service Control Manager | Service startup type changed |
| 7045 | Service Control Manager | A service was installed |

### Important Investigation Scenarios

**Unexpected shutdown — Event ID 6008**

Investigate:

- Whether the machine experienced a power interruption.
- Whether Event ID 41 is also present.
- Whether there were hardware or operating-system errors.
- Whether the shutdown was expected.

**Service installation — Event ID 7045**

Review:

- Service name.
- Service executable path.
- Service account.
- Installation timestamp.
- Whether the installation was authorized.

A newly installed service is not automatically malicious. It may be part of legitimate software installation or system maintenance.

---

# 4. Sysmon Event IDs

Sysmon is a Windows system monitoring tool from Microsoft Sysinternals.

It provides additional telemetry that can be useful for endpoint investigations.

Sysmon events are normally stored in:

`Microsoft-Windows-Sysmon/Operational`

## 4.1 Important Sysmon Events

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 1 | Process creation | Process execution investigation |
| 2 | File creation time changed | Review timestamp modifications |
| 3 | Network connection | Correlate process and network activity |
| 4 | Sysmon service state changed | Monitor Sysmon service status |
| 5 | Process terminated | Process lifecycle analysis |
| 6 | Driver loaded | Review driver activity |
| 7 | Image loaded | Review DLL and image loading |
| 8 | CreateRemoteThread | Investigate cross-process thread creation |
| 9 | RawAccessRead | Review raw disk access |
| 10 | ProcessAccess | Investigate process access |
| 11 | FileCreate | Monitor file creation |
| 12 | Registry object create/delete | Review registry changes |
| 13 | Registry value set | Monitor registry modifications |
| 14 | Registry object renamed | Review registry renaming |
| 15 | FileCreateStreamHash | Review alternate data stream creation |
| 16 | Sysmon configuration changed | Monitor configuration changes |
| 17 | Pipe created | Review named pipe creation |
| 18 | Pipe connected | Review named pipe connections |
| 19 | WMI filter activity | Review WMI filter creation |
| 20 | WMI consumer activity | Review WMI consumer creation |
| 21 | WMI consumer-to-filter binding | Review WMI bindings |
| 22 | DNS query | Investigate DNS activity |
| 23 | File deletion archived | Review file deletion |
| 24 | Clipboard activity | Review clipboard access telemetry |
| 25 | Process tampering | Investigate process image changes |
| 26 | File deletion detected | Review file deletion |

**Note:** Sysmon event availability and fields depend on the Sysmon version and configuration. Some events are not generated unless the relevant monitoring configuration is enabled.

## 4.2 Sysmon Event ID 1 — Process Creation

Important fields:

- Image
- CommandLine
- ParentImage
- ParentCommandLine
- User
- ProcessGuid
- Hashes
- CurrentDirectory

**Why ProcessGuid matters:**

Process IDs can be reused by Windows. ProcessGuid provides a more reliable identifier for correlating Sysmon events belonging to the same process.

## 4.3 Sysmon Event ID 3 — Network Connection

Important fields:

- Image
- ProcessId
- ProcessGuid
- SourceIp
- SourcePort
- DestinationIp
- DestinationPort
- Protocol

Use it to understand which process initiated a network connection.

## 4.4 Sysmon Event ID 22 — DNS Query

Important fields:

- Image
- ProcessId
- QueryName
- QueryStatus
- QueryResults

This event can help connect process execution with DNS activity.

---

# 5. PowerShell Event IDs

PowerShell can generate useful operational and security telemetry.

The relevant channel is:

`Microsoft-Windows-PowerShell/Operational`

| Event ID | Meaning | SOC Importance |
|---|---|---|
| 400 | PowerShell engine state changed to Available | PowerShell session activity |
| 403 | PowerShell engine state changed to Stopped | Session termination |
| 600 | Provider lifecycle event | PowerShell operational context |
| 4103 | Module logging information | Review logged module activity |
| 4104 | Script block logging | Review recorded script content |

### Event ID 4104 — Script Block Logging

This event can record PowerShell script block content when Script Block Logging is enabled.

Useful fields:

- ScriptBlockText
- ScriptBlockId
- Path
- MessageNumber
- MessageTotal

**SOC investigation questions:**

1. Which host generated the event?
2. Which account was associated with the activity?
3. What script content was recorded?
4. Was the activity expected?
5. Are there related process creation events?
6. Is there a corresponding network or file activity event?

Do not assume every PowerShell event is suspicious. PowerShell is widely used for legitimate administration and automation.

---

# 6. High-Priority Events for SOC L1

The following events are useful starting points for routine monitoring.

| Priority | Event ID | What to Investigate |
|---|---|---|
| High | 1102 | Security audit log cleared |
| High | 4720 | Unexpected account creation |
| High | 4728 / 4732 | Unexpected privileged group membership change |
| High | 7045 | Unexpected service installation |
| High | 4688 | Unusual process creation |
| High | 4625 | Repeated or unusual failed logons |
| High | 4624 | Unexpected successful logon |
| Medium | 4672 | Special privileges assigned |
| Medium | 4719 | Audit policy changed |
| Medium | Sysmon 1 | Process creation |
| Medium | Sysmon 3 | Network connection |
| Medium | Sysmon 11 | File creation |
| Medium | Sysmon 13 | Registry value changed |
| Medium | PowerShell 4104 | Script block activity |

Priority is contextual. A high-priority event does not automatically mean a confirmed security incident.

---

# 7. Useful Windows Event Log Commands

## 7.1 PowerShell — Read Security Events

Read recent successful logons:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20
```

Read recent failed logons:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 20
```

Read account creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4720
} -MaxEvents 20
```

Read process creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 20
```

## 7.2 Display Selected Fields

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

## 7.3 Read Sysmon Events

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

## 7.4 Read PowerShell Script Block Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 20
```

## 7.5 Export Events to EVTX

Export the Security log:

```powershell
wevtutil epl Security Security-Export.evtx
```

Export the System log:

```powershell
wevtutil epl System System-Export.evtx
```

Export Sysmon events:

```powershell
wevtutil epl Microsoft-Windows-Sysmon/Operational Sysmon-Export.evtx
```

**Evidence handling:** Preserve original exports, record the collection time and host identity, restrict access, and calculate hashes when appropriate. Exporting an event log does not by itself guarantee forensic integrity.

---

# 8. Event Correlation — Practical SOC Scenarios

An SOC analyst should not investigate events independently. Correlation helps reconstruct activity.

## Scenario 1 — Suspicious Authentication Pattern

Relevant events:

- 4625 — Failed logon
- 4624 — Successful logon
- 4672 — Special privileges assigned

Investigation workflow:

1. Identify the affected account.
2. Compare failed and successful authentication timestamps.
3. Compare source addresses and workstation names.
4. Review the successful logon's Logon Type.
5. Determine whether privileged activity followed.
6. Check whether the activity matches the user's normal behavior.
7. Document the evidence and conclusion.

**Possible conclusion:** Unusual authentication activity requiring further investigation.

Do not conclude that an account was compromised based only on these events.

## Scenario 2 — Unexpected Account and Group Changes

Relevant events:

- 4720 — Account created
- 4732 — Account added to a local security group
- 4624 — Successful logon
- 4672 — Special privileges assigned

Investigation workflow:

1. Identify who created the account.
2. Identify who changed group membership.
3. Determine whether the account was authorized.
4. Check whether it subsequently logged on.
5. Review associated privileged activity.
6. Compare the activity with approved administrative changes.

## Scenario 3 — Suspicious Process Activity

Relevant events:

- 4688 — Windows process creation
- Sysmon 1 — Process creation
- Sysmon 3 — Network connection
- Sysmon 11 — File creation

Investigation workflow:

1. Identify the process image and command line.
2. Review the parent process.
3. Identify the associated user.
4. Check related file creation events.
5. Review network connections associated with the process.
6. Correlate timestamps and process identifiers.
7. Determine whether the behavior is expected.

## Scenario 4 — Security Logging Changes

Relevant events:

- 4719 — System audit policy changed
- 1102 — Security audit log cleared
- Sysmon 16 — Sysmon configuration changed

Investigation workflow:

1. Identify the host and timestamp.
2. Identify the account associated with the change, where available.
3. Check whether the change was approved.
4. Review preceding administrative activity.
5. Determine whether monitoring coverage was affected.
6. Record the event and escalate if unauthorized.

---

# 9. Important Differences Between Windows Events and Sysmon

| Windows Security Log | Sysmon |
|---|---|
| Built into Windows auditing | Requires Sysmon installation and configuration |
| Records authentication and account activity | Provides detailed endpoint telemetry |
| Event 4688 records process creation when auditing is enabled | Event 1 records process creation |
| Event 4624 records successful logons | Sysmon 3 records network connections |
| Useful for identity and security auditing | Useful for process and endpoint investigation |

**Best practice:** Use Windows Security Logs and Sysmon together. They provide complementary information.

---

# 10. Common Mistakes Made by Junior SOC Analysts

1. Treating every Event ID 4625 as an attack.
2. Assuming Event ID 4672 always indicates malicious privilege escalation.
3. Ignoring Logon Type when investigating Event ID 4624.
4. Confusing Windows Security Event IDs with Sysmon Event IDs.
5. Ignoring timestamps and time-zone differences.
6. Looking at a single event without surrounding context.
7. Assuming an event exists even when the required audit policy is disabled.
8. Forgetting that Sysmon configuration determines which telemetry is collected.
9. Treating an event's absence as proof that an activity did not occur.
10. Writing an incident conclusion without supporting evidence.

---

# 11. Recommended Investigation Documentation Template

For each investigated event, record:

```text
Case ID:
Date and Time:
Hostname:
Event Log:
Event ID:
Source Provider:
Affected Account:
Source IP:
Logon Type:
Process Name:
Parent Process:
Related Event IDs:

What happened?

What evidence supports this interpretation?

Is the activity expected or authorized?

What additional information is required?

Analyst Assessment:

Severity:
Status:
Recommended Next Step:
```

---

# 12. Official Documentation

Use official documentation to verify event meanings and available fields.

- Microsoft Windows Security Auditing:
  https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-policy-recommendations

- Microsoft Audit Policy:
  https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy-recommendations

- Microsoft Sysmon:
  https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

- Microsoft Windows Event Log:
  https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log

- Microsoft PowerShell Logging:
  https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging

---

# 13. Personal Learning Checklist

Use this checklist to track practical understanding.

- [ ] Understand the structure of a Windows Event.
- [ ] Identify the main Windows Event Log channels.
- [ ] Understand Event ID 4624.
- [ ] Understand Event ID 4625.
- [ ] Understand Windows Logon Types.
- [ ] Investigate Event ID 4720.
- [ ] Investigate Event ID 4732.
- [ ] Understand Event ID 4688.
- [ ] Understand Event ID 1102.
- [ ] Understand Sysmon Event ID 1.
- [ ] Understand Sysmon Event ID 3.
- [ ] Understand Sysmon Event ID 11.
- [ ] Understand PowerShell Event ID 4104.
- [ ] Correlate multiple events into one timeline.
- [ ] Export and preserve Windows Event Logs.
- [ ] Write an investigation report based on collected evidence.

---

# 14. My Personal Notes

Use this section to add your own findings from practical labs.

## Event ID Notes

- Event ID:
- What I observed:
- Important fields:
- Why it matters:
- Related events:

## Investigation Cases

- Case name:
- Environment:
- Evidence collected:
- Timeline:
- Conclusion:
- Lessons learned:

> **Final principle:** A good SOC analyst does not simply memorize Event IDs. The analyst understands what generated the event, what its fields mean, how it relates to other events, and what evidence is required before reaching a conclusion.
