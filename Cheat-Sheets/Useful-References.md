# Useful References — SOC Analyst & Cybersecurity

A curated collection of trusted documentation, security frameworks, threat intelligence platforms, and practical learning resources for SOC Analysts, Incident Responders, and Cybersecurity Engineers.

The purpose of this reference is to help security professionals find reliable information during investigations, understand security events, validate indicators, and improve their technical knowledge.

---

## 1. Security Frameworks & Knowledge Bases

| Resource | Description | Link |
|---|---|---|
| MITRE ATT&CK | Knowledge base of adversary tactics, techniques, and procedures (TTPs). | https://attack.mitre.org/ |
| MITRE D3FEND | Defensive countermeasure knowledge base. | https://d3fend.mitre.org/ |
| Cyber Kill Chain | Framework describing common stages of cyber intrusions. | https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html |
| NIST Cybersecurity Framework | Framework for managing cybersecurity risks. | https://www.nist.gov/cyberframework |
| NIST SP 800-61 | Computer Security Incident Handling Guide. | https://csrc.nist.gov/pubs/sp/800/61/r3/final |
| OWASP | Application security guidance, risks, and testing resources. | https://owasp.org/ |

**When to use them:**
- Map suspicious behavior to MITRE ATT&CK techniques.
- Understand attacker behavior from a defensive perspective.
- Organize incident response activities.
- Identify appropriate defensive controls.

---

## 2. Windows Security & Event Logs

| Resource | Description | Link |
|---|---|---|
| Microsoft Event Viewer Documentation | Documentation for Windows event logging. | https://learn.microsoft.com/en-us/windows/security/ |
| Windows Security Auditing | Windows audit policies and security events. | https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/ |
| Windows Event Reference | Technical documentation for Windows events. | https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging |
| Sysinternals Suite | Official Microsoft troubleshooting and investigation utilities. | https://learn.microsoft.com/en-us/sysinternals/ |
| Sysmon Documentation | Sysmon installation, configuration, and event descriptions. | https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon |
| PowerShell Documentation | Official PowerShell commands and scripting reference. | https://learn.microsoft.com/en-us/powershell/ |

**Useful investigation topics:**
- Failed and successful logons.
- Account creation and privilege changes.
- Process creation and command-line activity.
- PowerShell execution.
- Service installation and persistence indicators.
- Sysmon process, network, and file events.

---

## 3. Linux Security & System Logs

| Resource | Description | Link |
|---|---|---|
| Linux man-pages | Official-style manual pages for Linux commands and system calls. | https://man7.org/linux/man-pages/ |
| systemd Documentation | Documentation for systemd and journald. | https://www.freedesktop.org/wiki/Software/systemd/ |
| journalctl Manual | Reference for querying systemd journal logs. | https://www.freedesktop.org/software/systemd/man/latest/journalctl.html |
| auditd Documentation | Linux Audit subsystem documentation. | https://github.com/linux-audit/audit-documentation |
| Ubuntu Server Documentation | Linux administration and security guidance. | https://documentation.ubuntu.com/server/ |
| Red Hat Security Documentation | Enterprise Linux security guidance. | https://docs.redhat.com/ |

**Useful investigation topics:**
- Authentication events.
- SSH access and failed login attempts.
- User and group modifications.
- Sudo activity.
- System service changes.
- Scheduled tasks and cron jobs.
- Linux Audit events.

---

## 4. SIEM Platforms & Log Analysis

| Resource | Description | Link |
|---|---|---|
| Splunk Documentation | Search, dashboards, alerts, and data management. | https://docs.splunk.com/ |
| Splunk Search Reference | SPL commands and search syntax. | https://docs.splunk.com/Documentation/Splunk/latest/SearchReference |
| Splunk Security Content | Detection searches and security analytics content. | https://research.splunk.com/ |
| Wazuh Documentation | SIEM/XDR platform documentation, agents, rules, and alerts. | https://documentation.wazuh.com/ |
| Elastic Security Documentation | SIEM, detection rules, investigations, and endpoint security. | https://www.elastic.co/guide/en/security/current/index.html |
| Sigma | Generic and vendor-neutral detection rule format. | https://sigmahq.io/ |
| SigmaHQ Rules | Community detection rules for security events. | https://github.com/SigmaHQ/sigma |

**Useful investigation topics:**
- Searching and filtering logs.
- Correlating events from multiple sources.
- Creating detection rules.
- Investigating alerts.
- Reducing false positives.
- Mapping detections to MITRE ATT&CK.

---

## 5. Threat Intelligence & IOC Investigation

These platforms help investigate suspicious indicators. A result from a threat intelligence platform is an investigative clue, not automatic proof that an indicator is malicious.

| Resource | Description | Link |
|---|---|---|
| VirusTotal | Analyze file hashes, domains, IPs, and URLs. | https://www.virustotal.com/ |
| AbuseIPDB | Check IP addresses reported for suspicious activity. | https://www.abuseipdb.com/ |
| URLhaus | Database of URLs associated with malware distribution. | https://urlhaus.abuse.ch/ |
| MalwareBazaar | Malware sample intelligence and metadata. | https://bazaar.abuse.ch/ |
| ThreatFox | IOC sharing and threat intelligence. | https://threatfox.abuse.ch/ |
| AlienVault OTX | Open threat intelligence and IOC research. | https://otx.alienvault.com/ |
| CISA Known Exploited Vulnerabilities | Catalog of vulnerabilities known to be exploited in the wild. | https://www.cisa.gov/known-exploited-vulnerabilities-catalog |
| NVD | National Vulnerability Database. | https://nvd.nist.gov/ |

**Important investigation precautions:**
- Do not upload confidential company files to public scanning services.
- Do not open suspicious URLs directly on your normal workstation.
- Check the indicator's context, age, and source.
- Correlate external intelligence with internal telemetry.
- A clean scan does not guarantee that a file or URL is safe.

---

## 6. Digital Forensics & Incident Response (DFIR)

| Resource | Description | Link |
|---|---|---|
| Autopsy | Digital forensics platform for disk investigations. | https://www.autopsy.com/ |
| The Sleuth Kit | Tools for forensic analysis of storage media. | https://www.sleuthkit.org/ |
| Volatility 3 | Memory forensics framework. | https://github.com/volatilityfoundation/volatility3 |
| Velociraptor | Digital forensics and endpoint visibility platform. | https://docs.velociraptor.app/ |
| Eric Zimmerman's Tools | Windows forensic analysis utilities. | https://ericzimmerman.github.io/ |
| KAPE | Tool for collecting and processing forensic artifacts. | https://www.kroll.com/en/insights/publications/cyber/kroll-artifact-parser-extractor-kape |
| SANS DFIR | Digital forensics and incident response resources. | https://www.sans.org/digital-forensics-incident-response/ |

**Useful investigation topics:**
- Evidence collection and preservation.
- Windows artifact analysis.
- Memory analysis.
- Timeline reconstruction.
- File-system investigation.
- Incident documentation.

---

## 7. Network Security & Traffic Analysis

| Resource | Description | Link |
|---|---|---|
| Wireshark Documentation | Network protocol analysis and packet inspection. | https://www.wireshark.org/docs/ |
| Wireshark Display Filters | Reference for display filter expressions. | https://www.wireshark.org/docs/man-pages/wireshark-filter.html |
| Zeek Documentation | Network security monitoring framework. | https://docs.zeek.org/ |
| Suricata Documentation | Network threat detection and IDS/IPS. | https://docs.suricata.io/ |
| Snort Documentation | Network intrusion detection and prevention. | https://docs.snort.org/ |
| Cisco Security Documentation | Network security and infrastructure guidance. | https://www.cisco.com/c/en/us/products/security/ |

**Useful investigation topics:**
- DNS queries and suspicious domains.
- HTTP and TLS connections.
- Unusual outbound connections.
- Network scanning indicators.
- IDS/IPS alerts.
- Communication between internal and external hosts.

---

## 8. Malware Analysis & File Investigation

| Resource | Description | Link |
|---|---|---|
| Ghidra | Software reverse engineering framework. | https://ghidra-sre.org/ |
| YARA | Pattern-matching tool for malware research. | https://yara.readthedocs.io/ |
| capa | Detect capabilities in executable files. | https://github.com/mandiant/capa |
| PE-bear | Windows executable analysis tool. | https://github.com/hasherezade/pe-bear |
| Detect It Easy | File type identification and analysis. | https://github.com/horsicq/Detect-It-Easy |
| REMnux | Linux toolkit for malware analysis. | https://remnux.org/ |
| FLARE-VM | Windows environment for reverse engineering and malware analysis. | https://github.com/mandiant/flare-vm |

**Useful investigation topics:**
- File metadata and hashes.
- Executable structure.
- Suspicious strings and imports.
- Malware behavior indicators.
- Static and dynamic analysis.

Only analyze suspicious files in an isolated, authorized lab environment.

---

## 9. Vulnerability Research & Security Advisories

| Resource | Description | Link |
|---|---|---|
| CVE | Common Vulnerabilities and Exposures database. | https://www.cve.org/ |
| NVD | Vulnerability details, CVSS information, and references. | https://nvd.nist.gov/ |
| CISA Advisories | Cybersecurity alerts and advisories. | https://www.cisa.gov/news-events/cybersecurity-advisories |
| CERT/CC | Vulnerability notes and coordination resources. | https://www.kb.cert.org/ |
| Exploit Prediction Scoring System (EPSS) | Estimates the probability of exploitation activity. | https://www.first.org/epss/ |
| FIRST CVSS | Common Vulnerability Scoring System documentation. | https://www.first.org/cvss/ |

**Useful investigation topics:**
- Understanding CVE identifiers.
- Assessing vulnerability severity.
- Checking known exploitation.
- Prioritizing remediation.
- Connecting vulnerabilities to affected assets.

---

## 10. Practical Learning & Training Platforms

| Resource | Description | Link |
|---|---|---|
| TryHackMe | Guided cybersecurity learning paths and labs. | https://tryhackme.com/ |
| CyberDefenders | Blue-team and SOC investigation challenges. | https://cyberdefenders.org/ |
| LetsDefend | SOC analyst simulation and alert investigation exercises. | https://letsdefend.io/ |
| Blue Team Labs Online | Practical defensive security challenges. | https://blueteamlabs.online/ |
| Malware Traffic Analysis | Network traffic analysis exercises and PCAP samples. | https://www.malware-traffic-analysis.net/ |
| Splunk Boss of the SOC | Practical Splunk security investigation datasets and challenges. | https://github.com/splunk/botsv3 |
| DetectionLab | Lab environment for detection engineering practice. | https://github.com/clong/DetectionLab |

Use these platforms to practice investigation methodology, not simply to collect completion badges.

---

## 11. Recommended Investigation Workflow

When investigating a suspicious alert, use this general workflow:

1. **Understand the alert**
   - Identify the detection source.
   - Read the alert description.
   - Identify the affected host, account, and timestamp.

2. **Collect evidence**
   - Review the original logs.
   - Identify related events.
   - Establish the relevant time window.

3. **Build context**
   - Check the user and host history.
   - Review process and network activity.
   - Compare activity with normal behavior.

4. **Validate indicators**
   - Investigate hashes, IPs, domains, and URLs.
   - Consult trusted threat intelligence sources.
   - Avoid relying on a single reputation result.

5. **Correlate findings**
   - Connect events across different log sources.
   - Map relevant behavior to MITRE ATT&CK.
   - Identify supporting and contradictory evidence.

6. **Assess and document**
   - Record findings and timestamps.
   - Explain the reasoning behind the conclusion.
   - State limitations and confidence level.
   - Recommend appropriate defensive actions.

---

## 12. How to Use This Reference Effectively

Do not try to memorize every website, tool, or framework.

Instead:

- Use Microsoft documentation when investigating Windows events.
- Use Linux manual pages when checking command behavior.
- Use Splunk or Wazuh documentation when analyzing SIEM alerts.
- Use MITRE ATT&CK to classify observed behavior.
- Use threat intelligence platforms to investigate IOCs.
- Use DFIR tools when evidence collection or deeper analysis is required.
- Use practical training platforms to improve investigation skills.

**Core principle:** A SOC Analyst should know how to find, validate, interpret, and apply reliable information—not just memorize tools and commands.

---

*This document is a living reference. Links, tools, and documentation may change over time. Verify the latest official documentation before using a resource in a production environment.*
