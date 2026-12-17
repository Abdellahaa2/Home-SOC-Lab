# Scenario 05 - Unusual Port / Network Discovery Activity

- **MITRE ATT&CK:** T1046 (Network Service Discovery), T1595 (Active Scanning)
- **Target:** Windows endpoint with Sysmon + Mini-SIEM v5.0
- **Telemetry:** Sysmon Event ID 3 (Network connection detected)
- **Detection Tool:** Mini-SIEM v5.0 + VirusTotal IP enrichment

## Objective

Verify that Mini-SIEM v5.0 detects outbound connections to non-whitelisted / unusual ports using Sysmon Event ID 3 telemetry and enriches the destination IP with VirusTotal reputation.

## Steps

1. Ran a local connection test from Administrator PowerShell:
   ```powershell
   Test-NetConnection -ComputerName 203.0.113.10 -Port 4444 -InformationLevel Quiet

 ## Evidence
 
1. SOC ALERT [MEDIUM] Popup



2. Log Entry

SOC_Alerts.txt: [MEDIUM] Unusual port connection: 104.29.133.57 on port 19325 | VT: 0 malicious / 0 suspicious / 92 engines

3. Related Project

[Mini-SIEM for Windows
](https://github.com/Abdellahaa2/Mini-SIEM)

3. Related Project

Mini-SIEM for Windows
