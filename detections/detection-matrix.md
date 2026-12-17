\# Detection Matrix



| Scenario | Telemetry | Detection Logic | MITRE | Tool |

|---|---|---|---|---|

| Brute Force | Security ID 4625 | 5-9 failed logins in 5 min = HIGH; 10+ = CRITICAL | T1110 | Mini-SIEM |

| SQL Injection | Web access log | Regex for UNION SELECT, OR 1=1, sleep(), information\_schema | T1190 | WebLog Threat Analyzer |

| Suspicious PowerShell | Sysmon ID 1 | powershell.exe with IEX, DownloadString, EncodedCommand, bypass, Invoke-WebRequest | T1059.001 | Mini-SIEM |

| Persistence (Run Key) | Registry / Startup / Sysmon | New Run key or service created | T1547.001 | Manual triage + Mini-SIEM |

| Nmap Port Scan | Sysmon ID 3 | Connections to unusual ports from another lab host | T1046 | Mini-SIEM |



