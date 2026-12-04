# Week 2 – Detection Engineering & Security Monitoring

## 1. Overview

This week focused on implementing and validating security detection capabilities using Wazuh SIEM and Windows event sources.

The work included configuring Windows audit policies, deploying Sysmon, enabling PowerShell Script Block Logging, and developing and testing five security detection use cases.

## 2. Audit Policy Configuration

Configured Windows Advanced Audit Policies through Group Policy to improve security event visibility.

**Key activities:**
- Configured authentication and account management auditing.
- Enabled Kerberos-related auditing.
- Enabled process creation auditing.
- Configured command-line inclusion in process creation events.
- Verified generated security events, including Event ID `4688`.

**Documentation:** [Audit Policy Configuration](01-Audit-Policy/Audit-Policy-Configuration.md)

## 3. Sysmon Deployment

Deployed Sysmon on Windows Server and Windows Client endpoints to provide additional endpoint telemetry.

**Key activities:**
- Used the SwiftOnSecurity Sysmon configuration.
- Installed and verified Sysmon on both endpoints.
- Confirmed Sysmon Operational event collection.
- Verified process creation telemetry through Event ID `1`.

**Documentation:** [Sysmon Deployment](02-Sysmon/Sysmon-Deployment.md)

## 4. PowerShell Script Block Logging

Enabled PowerShell Script Block Logging to capture executed PowerShell commands and script content.

**Key activities:**
- Enabled the logging policy through Group Policy.
- Applied the policy using `gpupdate /force`.
- Generated PowerShell test activity.
- Verified script block events through Event ID `4104`.

**Documentation:** [PowerShell Script Block Logging](03-PowerShell-Logging/PowerShell-Script-Block-Logging.md)

## 5. Detection Use Cases

Implemented and investigated five security detection use cases using Wazuh default rules and custom correlation rules.

| No. | Use Case | Detection |
|---|---|---|
| 01 | Windows Brute Force Detection | Repeated failed logon attempts |
| 02 | AD Account Creation Detection | New account creation followed by suspicious logon |
| 03 | Windows Privilege Escalation | Addition of a user to Domain Admins |
| 04 | Suspicious PowerShell Execution | Encoded and suspicious PowerShell commands |
| 05 | Windows Security Log Cleared | Windows Security audit log clearing |

**Detailed documentation and evidence:** [Detection Use Cases](04-Use-Cases/README.md)

## 6. Final Detection Results

The following screenshots present the consolidated detection results and MITRE ATT&CK mappings for the implemented use cases.

### Consolidated Wazuh Alerts

![Final Wazuh Alerts](Images/Final-Results/last-alert.png)

### MITRE ATT&CK Mapping – Overview 1

![MITRE ATT&CK Results 1](Images/Final-Results/1%20last-mitre.png)

### MITRE ATT&CK Mapping – Overview 2

![MITRE ATT&CK Results 2](Images/Final-Results/2last-mitre.png)

## 7. Key Outcomes

- Improved Windows security event visibility through Advanced Audit Policies.
- Deployed Sysmon on Windows endpoints for enhanced telemetry.
- Enabled PowerShell script-level logging and verified Event ID `4104`.
- Implemented five detection use cases.
- Developed custom Wazuh correlation rules for selected scenarios.
- Investigated generated alerts and reviewed their MITRE ATT&CK mappings.

## 8. Status

**Week 2 Completed** – Security logging configurations, endpoint telemetry collection, detection engineering, alert investigation, and MITRE ATT&CK mapping were implemented and documented.