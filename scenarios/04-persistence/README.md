\# Scenario 04 - Registry Run Key Persistence



\- MITRE ATT\&CK: T1547.001 (Registry Run Keys / Startup Folder)

\- Telemetry: Registry changes, Sysmon, autoruns review



\## Steps

1\. In an isolated lab VM, create a harmless test entry under:

&#x20;  `HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run`

2\. Observe the new persistence entry.

3\. Verify visibility via Sysmon/registry monitoring and manual triage.



\## Triage

\- Inspect executable path and hash.

\- Remove test entry and document.



\## Evidence

\- Screenshot of test registry entry (lab only)

\- Notes on triage steps

