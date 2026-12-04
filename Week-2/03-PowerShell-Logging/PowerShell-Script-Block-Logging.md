# PowerShell Script Block Logging Configuration

## 1. Objective

Enable PowerShell Script Block Logging to capture the content of executed PowerShell commands and scripts, providing detailed visibility for security monitoring, suspicious script investigation, and SIEM detection engineering.

## 2. Environment

- **Domain Controller:** Windows Server 2022
- **Hostname:** PDC2022
- **Domain:** test.local
- **Group Policy Object:** SOC-Audit-Policy
- **Target Systems:** Domain Controller and domain-joined Windows 10 Client

## 3. Group Policy Configuration

PowerShell Script Block Logging was configured through the existing `SOC-Audit-Policy` GPO.

**Configuration path:**

`Computer Configuration > Policies > Administrative Templates > Windows Components > Windows PowerShell`

**Policy setting:**

`Turn on PowerShell Script Block Logging` → Enabled

![PowerShell Script Block Logging Enabled](Images/2.png)

## 4. Apply Group Policy

The updated Group Policy settings were applied using:

```powershell
gpupdate /force
```

The policy was applied on the Domain Controller and Windows 10 Client.

![Group Policy Update](Images/3.png)

## 5. Functional Testing

A PowerShell command was executed to generate test activity:

```powershell
Get-Process
```

This command was used to verify that PowerShell script execution was being recorded.

![PowerShell Test Command](Images/4.png)

## 6. Event Log Verification

PowerShell Script Block Logging events were verified through:

`Event Viewer > Applications and Services Logs > Microsoft > Windows > PowerShell > Operational`

**Expected Event ID:** 4104

Event ID 4104 was successfully generated, and the executed PowerShell command content was visible in the event details.

![PowerShell Event ID 4104](Images/6.png)

## 7. Final Configuration Summary

| Configuration | Result |
|---|---|
| PowerShell Script Block Logging | Enabled |
| Group Policy Update | Applied |
| PowerShell Test Command | Executed |
| Event ID 4104 | Successfully verified |
| Script Block Content | Captured in event details |

## 8. Security Monitoring Relevance

PowerShell Script Block Logging provides visibility into PowerShell execution activity and supports:

- Suspicious PowerShell execution detection.
- Investigation of potentially malicious scripts.
- Identification of suspicious command activity.
- Analysis of script execution behavior.
- SIEM correlation and alert investigation.

The generated Event ID 4104 telemetry provides valuable evidence for detecting and investigating suspicious PowerShell activity within the SOC environment.