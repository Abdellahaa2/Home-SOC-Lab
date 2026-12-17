\# Scenario 01 - Brute Force Login



\- MITRE ATT\&CK: T1110 (Brute Force)

\- Attacker: Kali Linux / repeated failed logins

\- Target: Windows lab account or lab service



\## Steps

1\. Trigger 5-10 failed authentication attempts within 5 minutes in the lab.

2\. Run Mini-SIEM: `.\\MiniSIEM.ps1`

3\. Observe popup, SOC\_Alerts.txt, dashboard, and email alert (HIGH/CRITICAL only).



\## Telemetry

\- Windows Security Event ID 4625 (failed logon)



\## Detection

\- 5-9 failures = HIGH

\- 10+ failures = CRITICAL



\## Evidence

\- Screenshot of SOC ALERT popup

\- SOC\_Alerts.txt entry

\- Dashboard screenshot



