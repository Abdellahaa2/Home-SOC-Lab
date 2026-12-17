# Scenario 04 - Registry Run Key Persistence

- **MITRE ATT&CK:** T1547.001 (Registry Run Keys / Startup Folder)
- **Target:** Windows endpoint (current-user registry hive)
- **Telemetry:** Registry keys, Sysmon, manual triage
- **Detection Tool:** Manual registry triage + Mini-SIEM correlation

## Objective

Simulate a common persistence technique by adding a harmless executable to the current-user Run key, verify the entry, document triage steps, and remove it immediately.

## Steps

**Step 1 - Create harmless test persistence entry:**

    New-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "LabPersistenceTest" -Value "C:\Windows\System32\notepad.exe" -PropertyType String -Force

**Step 2 - Verify persistence entry exists:**

    Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" | Select-Object LabPersistenceTest

**Step 3 - Evidence:**

<img width="931" height="150" alt="Capture d&#39;écran 2026-12-17 161955" src="https://github.com/user-attachments/assets/dbcea3c6-4a7c-41cf-a824-1c01e17bf261" />


Observed Output:
- Value Name: `LabPersistenceTest`
- Value Data: `C:\Windows\System32\notepad.exe`
- Registry Path: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`

**Step 4 - Remove test entry after evidence capture:**

    Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "LabPersistenceTest"

**Step 5 - Triage Notes:**

- Run keys in `HKCU\...\Run` and `HKLM\...\Run` execute programs at user logon.
- Common attacker persistence technique (MITRE T1547.001).
- Triage: identify new/unexpected Run entries, check executable path and file hash, verify signature, remove if unauthorized.
- In a real SOC, correlate with Sysmon Event ID 13 (Registry value set) and process creation at logon.

## Related Project

[Mini-SIEM for Windows](https://github.com/Abdellahaa2/Mini-SIEM)
