# Week 2 – Detection Use Cases

## Overview

This section documents five security detection use cases implemented and investigated using Wazuh SIEM.

Each use case includes its objective, attack simulation or test, detection logic, relevant Wazuh alerts, and MITRE ATT&CK mapping.

## Use Cases

| No. | Use Case | Detection |
|---|---|---|
| 01 | [Windows Brute Force Detection](UC1-Windows-Brute-Force/Windows-Brute-Force-Detection.md) | Repeated failed Windows logon attempts |
| 02 | [AD Account Creation Detection](UC2-AD-Account-Creation/AD-Account-Creation-Detection.md) | Suspicious account creation and subsequent logon |
| 03 | [Windows Privilege Escalation Detection](UC3-Privilege-Escalation/Privilege-Escalation-Detection.md) | Addition of a user to Domain Admins |
| 04 | [Suspicious PowerShell Execution Detection](UC4-Suspicious-PowerShell/Suspicious-PowerShell-Detection.md) | Suspicious and encoded PowerShell execution |
| 05 | [Windows Security Log Cleared Detection](UC5-Security-Log-Cleared/Security-Log-Cleared-Detection.md) | Detection of Windows Security log clearing |

## Detection Summary

The five use cases demonstrate the use of Wazuh default detection rules and custom correlation rules to identify suspicious authentication activity, account manipulation, privilege escalation, suspicious PowerShell execution, and security log clearing.

Detection results and MITRE ATT&CK mappings are documented within each use case and in the [Final Results](../Images/Final-Results/) folder.