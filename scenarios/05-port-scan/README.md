\# Scenario 05 - Nmap Port Scan



\- MITRE ATT\&CK: T1046 (Network Service Discovery)

\- Telemetry: Sysmon Event ID 3 (network connections)



\## Steps

1\. From Kali VM, run Nmap against the Windows lab VM IP.

2\. Run Mini-SIEM.

3\. Review unusual port connection alerts (MEDIUM) and logs.



\## Detection

\- Sysmon ID 3 connections to non-whitelisted ports = MEDIUM

\- Private IP filtering is documented in Mini-SIEM rules.



\## Evidence

\- Nmap terminal output screenshot

\- SOC\_Alerts.txt entries

