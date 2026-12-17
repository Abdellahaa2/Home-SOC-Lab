\# Scenario 02 - SQL Injection (DVWA)



\- MITRE ATT\&CK: T1190 (Exploit Public-Facing Application)

\- Target: DVWA / local vulnerable web app in lab



\## Steps

1\. Send SQLi payloads (`' OR 1=1--`, `UNION SELECT ...`) against the lab target.

2\. Capture web server access log.

3\. Run WebLog Threat Analyzer: `python analyzer.py access.log`



\## Detection

\- SQL Injection = CRITICAL (T1190)

\- sqlmap User-Agent = MEDIUM (T1595)



\## Evidence

\- Terminal summary output

\- report.html screenshot / live link

