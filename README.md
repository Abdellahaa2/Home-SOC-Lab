\# Home SOC Lab - Attack \& Detection Write-ups



A self-built Security Operations Center (SOC) lab documenting how attacks are simulated in an isolated environment, what telemetry they generate on Windows and web servers, and how they are detected using my Mini-SIEM and WebLog Threat Analyzer projects.



> All activity was performed inside my own isolated lab VMs. No external systems were targeted.



\## Lab Architecture



| Component | Role |

|---|---|

| Windows 10/11 Host / VM | Victim endpoint with Sysmon, Windows Security logs, Mini-SIEM v5.0 |

| Kali Linux VM | Attacker machine (Nmap, Hydra, SQLi payloads, testing) |

| Mini-SIEM v5.0 | PowerShell detection engine, email alerts, HTML dashboard |

| WebLog Threat Analyzer v1.0 | Python analyzer for Apache/Nginx access logs |

| DVWA / local web app | Deliberately vulnerable target for SQLi testing |



\## Detection Coverage (MITRE ATT\&CK)



| # | Scenario | Attack Technique | Telemetry | Tool | Severity |

|---|---|---|---|---|---|

| 01 | Brute Force Login | T1110 | Security Event ID 4625 | Mini-SIEM | HIGH / CRITICAL |

| 02 | SQL Injection (DVWA) | T1190 | Web access log | WebLog Threat Analyzer | CRITICAL |

| 03 | Suspicious PowerShell Execution | T1059.001 | Sysmon Event ID 1 | Mini-SIEM | HIGH / CRITICAL |

| 04 | Registry Run Key Persistence | T1547.001 | Registry / Startup / Sysmon | Manual triage + Mini-SIEM | HIGH |

| 05 | Nmap Port Scan | T1046 | Sysmon Event ID 3 / Network logs | Mini-SIEM | MEDIUM |



\## Repository Structure



\- `architecture/` - lab diagram and setup notes

\- `scenarios/` - step-by-step attack simulation + telemetry + detection evidence

\- `detections/` - detection matrix mapped to MITRE ATT\&CK

\- `screenshots/` - alert popups, logs, dashboards, report previews



\## What This Demonstrates



\- Building an isolated Windows + Kali lab

\- Generating and observing real attack telemetry

\- Writing and tuning detection rules (Sysmon, Windows Security, web logs)

\- Mapping detections to MITRE ATT\&CK

\- Documenting incidents and findings like a SOC analyst



\## Related Projects



\- \[Mini-SIEM for Windows](https://github.com/Abdellahaa2/Mini-SIEM)

\- \[WebLog Threat Analyzer](https://github.com/Abdellahaa2/WebLog-Threat-Analyzer)

