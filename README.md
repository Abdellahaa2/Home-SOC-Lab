# Home SOC Lab - Attack & Detection Write-ups

A self-built Security Operations Center (SOC) lab documenting how attacks are simulated in an isolated environment, what telemetry they generate on Windows and web servers, and how they are detected using my Mini-SIEM and WebLog Threat Analyzer projects.

> All activity was performed inside my own isolated lab environment. No external systems were targeted.

# Lab Architecture

```text
+---------------------------+          +---------------------------+
|      Kali Linux VM        |          |     Windows Endpoint      |
|  (Attacker / Testing)     |          |  (Victim / Telemetry)     |
|                           |  Lab LAN |                           |
|  - Nmap                   |--------->|  - Sysmon (ID 1, 3)       |
|  - Hydra                  |          |  - Security Log (4625)    |
|  - SQLi payloads / curl   |          |  - Mini-SIEM v5.0         |
|                           |          |  - SOC_Alerts.txt         |
+---------------------------+          |  - index.html dashboard   |
                                       +---------------------------+
                                                    |
                                                    | Web access logs
                                                    v
                                       +---------------------------+
                                       | WebLog Threat Analyzer    |
                                       | (Python CLI + report.html)|
                                       +---------------------------+
```

## Detection Coverage (MITRE ATT&CK)

| # | Scenario | Attack Technique | Telemetry | Tool | Severity | Status |
|---|---|---|---|---|---|---|
| 01 | Brute Force Login | T1110 | Security Event ID 4625 | Mini-SIEM | HIGH / CRITICAL | Tested |
| 02 | Web SQL Injection | T1190, T1059, T1059.007, T1006 | Web access log | WebLog Threat Analyzer | CRITICAL / HIGH | Tested |
| 03 | Suspicious PowerShell | T1059.001 | Sysmon Event ID 1 | Mini-SIEM | HIGH / CRITICAL | Tested |
| 04 | Registry Run Key Persistence | T1547.001 | Registry / manual triage | Manual + Mini-SIEM | HIGH | Tested |
| 05 | Unusual Port / Network Discovery | T1046, T1595 | Sysmon Event ID 3 | Mini-SIEM | MEDIUM | Tested |

## Repository Structure

- `architecture/` - lab diagram and setup notes
- `scenarios/` - step-by-step attack simulation + telemetry + detection evidence
- `detections/` - detection matrix mapped to MITRE ATT&CK
- `screenshots/` - alert popups, logs, dashboards, report previews

## What This Demonstrates

- Building an isolated Windows + local lab
- Generating and observing real attack telemetry
- Writing and tuning detection rules (Sysmon, Windows Security, web logs)
- Mapping detections to MITRE ATT&CK
- Documenting incidents and findings like a SOC analyst

## Related Projects

- [Mini-SIEM for Windows](https://github.com/Abdellahaa2/Mini-SIEM)
- [WebLog Threat Analyzer](https://github.com/Abdellahaa2/WebLog-Threat-Analyzer)
