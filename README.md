# Detection and Investigation Labs: Harshita Sai Putha
SOC Analyst | Hands-on blue-team labs in Active Directory, Windows event logging, Sigma, Splunk and Microsoft Sentinel
[LinkedIn](https://www.linkedin.com/in/harshita-sai-putha)

## About

I'm looking for an entry-level SOC Analyst (L1) role. I build those skills in a home lab: I set up an Active Directory domain, collect Windows event logs, simulate attacks against my own machines, write detections for them in Splunk and Microsoft Sentinel, and triage the incidents those detections raise. Along the way I've also worked with Azure monitoring (Arc, Azure Monitor Agent, Sentinel) and written small Python tools. Each write-up covers what broke as well as what worked, and what the results can't prove.

## Skills

| Category | Tools / Areas |
|---|---|
| SOC / Detection | Splunk (SPL), Microsoft Sentinel (KQL), Sigma, Windows Event Viewer, Active Directory, event log analysis, audit policy configuration, MITRE ATT&CK mapping, ATT&CK Navigator, Sysmon, Atomic Red Team, detection engineering, alert triage and rule tuning |
| Cloud | Azure Arc, Azure Monitor Agent, Microsoft Sentinel, data collection rules, Azure Activity, Entra ID audit logs, Azure VMs, network security groups |
| Networking | Static IPs, DNS and isolated lab networks (VirtualBox) |
| Automation / Scripting | Python (file handling, regex, log parsing, REST APIs with requests), Git/GitHub, GitHub Actions |
| OS | Windows Server 2022 and 2025, Windows 11 |

## Write-ups

### Featured
- [Simulating Attacker Techniques, Detecting Them in Microsoft Sentinel and Fixing the Gaps (KQL)](soc-portfolio/sentinel-attack-simulation/README.md)
- [Detection-as-Code with Sigma (Sentinel + Splunk)](soc-portfolio/sigma-detection-as-code/README.md)
- [Triaging Sentinel Incidents and Tuning a Noisy Rule (Azure Activity and Entra ID)](soc-portfolio/sentinel-cloud-identity-ops/README.md)
- [Detecting Repeated Failed Logons with Splunk (T1110.001)](soc-portfolio/splunk-bruteforce-detection/README.md)

### Earlier labs
- [Built My First Active Directory SOC Lab](soc-detection-labs/active-directory-soc-lab/README.md)
- [Hunting Encoded PowerShell with Microsoft Sentinel (KQL, T1059.001)](soc-portfolio/kql-encoded-powershell/README.md)
- [Getting Windows Logs into Microsoft Sentinel and Finding Failed Logons (KQL)](soc-portfolio/sentinel-windows-security-lab/README.md)

### Python tools
- [Phishing Campaign Linker: Grouping Reported Emails into Campaigns](https://github.com/puthasaiharshita/phishing-campaign-linker) (separate repo)
- [IOC Enrichment Tool: VirusTotal and AbuseIPDB Lookups](https://github.com/puthasaiharshita/ioc-enrichment-tool) (separate repo)
- [Auth Log Parser: Finding Brute-Force Sources in Linux SSH Logs](soc-portfolio/python-log-parser/README.md)

## What I'm working on next

- Network analysis: reading packet captures in Wireshark and testing Suricata and Zeek on them
- Incident response: a full investigation of one case, with a timeline, an incident report and the network and endpoint evidence
- Phishing campaign linker: weighting rare clues higher so shared hosting like googleapis.com stops merging unrelated emails

## Structure

```
.
├── .github/workflows/        (Sigma CI)
├── soc-detection-labs/
│   └── active-directory-soc-lab/
└── soc-portfolio/
    ├── sentinel-attack-simulation/
    ├── sigma-detection-as-code/
    ├── sentinel-cloud-identity-ops/
    ├── splunk-bruteforce-detection/
    ├── kql-encoded-powershell/
    ├── sentinel-windows-security-lab/
    └── python-log-parser/
```
