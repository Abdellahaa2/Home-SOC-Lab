## Detection Coverage (MITRE ATT&CK)

| # | Scenario | Attack Technique | Telemetry | Tool | Severity | Status |
|---|---|---|---|---|---|---|
| 01 | Brute Force Login | T1110 | Security Event ID 4625 | Mini-SIEM | HIGH / CRITICAL | ✅ Tested |
| 02 | Web SQL Injection | T1190, T1059, T1059.007, T1006 | Web access log | WebLog Threat Analyzer | CRITICAL / HIGH | ✅ Tested |
| 03 | Suspicious PowerShell | T1059.001 | Sysmon Event ID 1 | Mini-SIEM | HIGH / CRITICAL | ✅ Tested |
| 04 | Registry Run Key Persistence | T1547.001 | Registry / manual triage | Manual + Mini-SIEM | HIGH | ✅ Tested |
| 05 | Unusual Port / Network Discovery | T1046, T1595 | Sysmon Event ID 3 | Mini-SIEM | MEDIUM | ✅ Tested |
