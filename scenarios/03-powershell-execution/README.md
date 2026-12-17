\# Scenario 03 - Suspicious PowerShell Execution



\- MITRE ATT\&CK: T1059.001 (PowerShell)

\- Telemetry: Sysmon Event ID 1



\## Steps

1\. Run suspicious PowerShell test command in lab, e.g.:

&#x20;  `powershell.exe -NoProfile -Command "Invoke-WebRequest -Uri 'http://example.com' -UseBasicParsing"`

2\. Run Mini-SIEM immediately.



\## Detection

\- PowerShell with Invoke-WebRequest = HIGH

\- PowerShell with IEX/DownloadString/EncodedCommand = CRITICAL



\## Evidence

\- SOC ALERT popup screenshot

\- SOC\_Debug.log showing: Email sent for HIGH alert

\- Blurred Gmail alert screenshot

