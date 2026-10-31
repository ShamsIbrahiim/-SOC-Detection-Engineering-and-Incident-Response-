# Normalized Field Mapping

## 1. Overview

This document maps the structured fields extracted by Wazuh from Windows and Linux logs. These fields help identify event sources, understand system activities, and support security monitoring and detection engineering.

## 2. Windows 10 – Application Event

**Agent:** Windows-Client

**Event ID:** 302

**Event Channel:** Application

| Field Name | Description | Observed Value |
|---|---|---|
| `agent.name` | Name of the reporting agent | Windows-Client |
| `agent.id` | Unique agent identifier | 002 |
| `agent.ip` | Endpoint IP address | 192.168.163.4 |
| `manager.name` | Wazuh manager name | ubunto-server |
| `data.win.system.eventID` | Windows Event ID | 302 |
| `data.win.system.channel` | Windows event channel | Application |
| `data.win.system.level` | Event severity level | 4 |
| `data.win.system.message` | Event description | The database engine has successfully completed recovery steps. |

## 3. Windows Server 2022 – Security Event

**Agent:** Windows-DC

**Event ID:** 4634

**Event Description:** An account was successfully logged off.

| Field Name | Description | Observed Value |
|---|---|---|
| `agent.name` | Name of the reporting agent | Windows-DC |
| `agent.id` | Unique agent identifier | 001 |
| `agent.ip` | Endpoint IP address | 192.168.163.3 |
| `manager.name` | Wazuh manager name | ubunto-server |
| `data.win.system.eventID` | Windows Event ID | 4634 |
| `data.win.eventdata.targetUserName` | Account associated with the logoff event | PDC2022$ |
| `data.win.eventdata.targetDomainName` | Account domain | TEST |
| `data.win.eventdata.targetUserSid` | Security identifier of the account | S-1-5-18 |
| `data.win.eventdata.logonType` | Logon session type | 3 |
| `data.win.eventdata.targetLogonId` | Logon session identifier | 0x217314 |

## 4. Red Hat Enterprise Linux – SSH/PAM Authentication Event

**Agent:** RHEL-Endpoint

**Event Description:** Failed user authentication attempt.

| Field Name | Description | Observed Value |
|---|---|---|
| `agent.name` | Name of the reporting agent | RHEL-Endpoint |
| `agent.id` | Unique agent identifier | 003 |
| `agent.ip` | Endpoint IP address | 192.168.163.5 |
| `manager.name` | Wazuh manager name | ubunto-server |
| `predecoder.program_name` | Program that generated the log | sshd |
| `data.srcip` | Source IP address | 192.168.163.131 |
| `data.dstuser` | Target username | shams |
| `data.srcuser` | Source username reported by PAM | shams |
| `rule.level` | Wazuh alert severity level | 5 |
| `rule.description` | Alert description | PAM: User login failed |
| `rule.groups` | Alert classification groups | pam, syslog, authentication_failed |

## 5. Common Fields Across Log Sources

| Field | Purpose |
|---|---|
| `agent.name` | Identifies the endpoint |
| `agent.id` | Identifies the Wazuh agent |
| `agent.ip` | Identifies the endpoint IP |
| `manager.name` | Identifies the Wazuh manager |
| `timestamp` | Records when the event occurred |

## 6. Detection and Investigation Usage

- **Endpoint Identification:** Use `agent.name` and `agent.ip` to identify the affected endpoint.
- **Windows Event Analysis:** Use `data.win.system.eventID` to identify specific Windows activities.
- **Account Investigation:** Use `data.win.eventdata.targetUserName` and `data.dstuser` to identify involved accounts.
- **Authentication Investigation:** Use `data.srcip` to trace the source of failed Linux login attempts.
- **Alert Prioritization:** Use `rule.level` to assess Wazuh alert severity.

## 7. Summary

Wazuh extracts structured fields from the onboarded Windows and Linux endpoints. These fields provide the information needed for event investigation, correlation, and security detection development.