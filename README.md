# SOC Home Lab: Wazuh SIEM, Sysmon & MITRE ATT&CK

Hands-on Blue Team lab built during my cybersecurity internship at the Office of Information Security and Digital Risks, Astana IT University (June 8 – July 4, 2026).

I deployed an isolated lab, connected Windows and Linux endpoints to a Wazuh SIEM, wrote and tested my own detection rule, and investigated simulated attacks from Kali Linux, mapping what I found to MITRE ATT&CK.

> All attacks were run only inside an isolated virtual lab that I own.

## Lab architecture

| Host | IP | Role |
| --- | --- | --- |
| Ubuntu (Docker host) | – | Wazuh Manager, Indexer, Dashboard |
| Kali Linux | 192.168.10.13 | Attacker machine (simulated attacks, Nmap) |
| Windows 11 | 192.168.10.16 | Target with Wazuh agent + Sysmon (RDP enabled) |

Tools: VirtualBox, Docker, Wazuh, Sysmon, Nmap, PowerShell, Windows Event Logs.

Network diagram: [network-diagram.png](network-diagram.png)

## What I did

| Area | What I did |
| --- | --- |
| **Lab & SIEM** | Built the isolated lab (VirtualBox, Docker), deployed Wazuh (Manager, Indexer, Dashboard), connected Windows and Linux endpoints through Wazuh agents and Sysmon |
| **Brute-force detection** | Wrote a custom rule for RDP brute-force (Windows Event ID 4625, more than 5 failed logins in 5 minutes) and confirmed it fires on attacks simulated from Kali |
| **Recon investigation** | Investigated reconnaissance commands (`net user`, `whoami`, `tasklist`, `ipconfig`) in Sysmon Event ID 1 and mapped them to MITRE ATT&CK |
| **PowerShell monitoring** | Enabled Script Block Logging, analysed alerts including remote execution via `Invoke-Command` (rule level 14) and assessed false-positive risk |
| **File Integrity Monitoring** | Configured FIM on Windows and Linux and traced file creation, modification and deletion through SIEM alerts |
| **Network & vulnerabilities** | Ran Nmap scans, scanned for vulnerabilities with Wazuh and documented CVEs with remediation steps |
| **Web security basics** | Tested weak credentials, SQL injection and XSS (OWASP Juice Shop) and looked at how they appear in web logs and the SIEM |

## MITRE ATT&CK mapping

| Technique | ID | Observed as |
| --- | --- | --- |
| Account Discovery | T1087 | `net user` |
| System Owner/User Discovery | T1033 | `whoami` |
| Process Discovery | T1057 | `tasklist` |
| System Network Configuration Discovery | T1016 | `ipconfig` |
| System Information Discovery | T1082 | system info commands |

Full table: [`docs/mitre-attack-mapping.md`](docs/mitre-attack-mapping.md)

## Key findings

- **Monitoring blind spot:** Nmap scans were not detected by host-based agents. Network-level detection (Suricata or Zeek) is needed to cover this gap.
- **PowerShell noise:** remote execution via `Invoke-Command` raised a high-level alert. It is useful, but it needs tuning to separate admin activity from attacks.
- **Detection needs testing:** the RDP brute-force rule only became trustworthy after I tested it against real simulated attacks.

## Screenshots

![Wazuh dashboard](01-wazuh-dashboard.png)
![RDP brute-force alert](02-rdp-bruteforce-alert.png)
![FIM alert](03-fim-alert.png)

## Repository structure

```
├── README.md
├── report/               Full technical report (PDF)
├── detection-rules/      Custom Wazuh rule (RDP brute-force)
├── screenshots/          Dashboards and alerts
└── docs/                 Network diagram, MITRE ATT&CK mapping
```

## Limitations

- Host-based agents did not detect Nmap scans; network-level detection (Suricata or Zeek) would be needed to cover this gap.
- The lab is small (3 hosts), so the rules were not tested under realistic log volume.
## About me

Aruzhan Abdulina, cybersecurity student at Astana IT University (graduating 2027), looking for a SOC analyst internship or junior position in Astana.

LinkedIn: [aruzhan-abdulina](https://www.linkedin.com/in/aruzhan-abdulina-709725327)
