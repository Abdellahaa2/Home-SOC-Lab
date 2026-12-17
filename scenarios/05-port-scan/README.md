# Scenario 05 - Unusual Port / Network Discovery Activity

- **MITRE ATT&CK:** T1046 (Network Service Discovery), T1595 (Active Scanning)
- **Target:** Windows endpoint with Sysmon + Mini-SIEM v5.0
- **Telemetry:** Sysmon Event ID 3 (Network connection detected)
- **Detection Tool:** Mini-SIEM v5.0 + VirusTotal IP enrichment

## Objective

Verify that Mini-SIEM v5.0 detects outbound connections to non-whitelisted / unusual ports using Sysmon Event ID 3 telemetry and enriches the destination IP with VirusTotal reputation.

## Steps

**Step 1 - Local connection test from Administrator PowerShell:**
    Test-NetConnection -ComputerName 203.0.113.10 -Port 4444 -InformationLevel Quiet

**Step 2 - Run Mini-SIEM immediately:**
    cd "C:\Users\anakr\OneDrive\Desktop\TEST 001"
    .\MiniSIEM.ps1

**Step 3 - Check logs:**
    Get-Content "$env:USERPROFILE\OneDrive\Desktop\SOC_Debug.log" -Tail 5
    Get-Content "$env:USERPROFILE\OneDrive\Desktop\SOC_Alerts.txt" -Tail 3

**Step 4 - Evidence:**

Popup Alert (Mini-SIEM v5.0):

<img width="397" height="142" alt="alert_medium_portscan" src="https://github.com/user-attachments/assets/e4a8a486-5cd3-4705-a6aa-d881a1779f03" />


Alert Log Entry (SOC_Alerts.txt):

    [2026-12-17] [MEDIUM] Unusual port connection: 104.29.133.57 on port 19325 | VT: 0 malicious / 0 suspicious / 92 engines

**Step 5 - Observed Detection:**

| Field | Value |
|---|---|
| Severity | MEDIUM |
| Destination IP | 104.29.133.57 |
| Destination Port | 19325 |
| VirusTotal Result | 0 malicious / 0 suspicious / 92 engines |
| Telemetry Source | Sysmon Event ID 3 |
| Detection Rule | Non-whitelisted port + VirusTotal enrichment |

Sysmon Event ID 3 captured an outbound connection to non-whitelisted port 19325. Mini-SIEM ignored private IP ranges and standard ports (80, 443, 53, 22), flagged the connection as MEDIUM, and enriched 104.29.133.57 via VirusTotal (0/0/92 clean).

## Triage Notes

- Mini-SIEM ignores private IPs (192.168.x.x, 10.x.x.x, 172.16-31.x.x, 127.0.0.1, link-local IPv6) and common ports (80, 443, 53, 22) to reduce noise.
- Port 19325 is a high non-standard port, so it triggered the unusual-port rule.
- VirusTotal returned clean (0 malicious / 0 suspicious / 92 engines), so this is a low-risk MEDIUM event.
- In a real SOC, correlate with the initiating process (Sysmon ID 1) and firewall/proxy logs.

## Related Project

[Mini-SIEM for Windows](https://github.com/Abdellahaa2/Mini-SIEM)
