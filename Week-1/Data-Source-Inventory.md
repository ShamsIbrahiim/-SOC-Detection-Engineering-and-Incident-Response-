# Data Source Inventory

## 1. Overview

This document identifies the log sources integrated into the Wazuh SIEM lab environment, including their IP addresses, roles, collected log types, and onboarding status.

## 2. Implemented Log Sources

| Log Source | System | IP Address | Log Types | Status | Purpose |
|---|---|---|---|---|---|
| Windows Endpoint | Windows 10 | 192.168.163.4 | Windows Event Logs, authentication events, and system events | Onboarded | Monitor endpoint activity and detect suspicious login attempts. |
| Identity Infrastructure | Windows Server 2022 (Active Directory / DNS) | 192.168.163.3 | Security Events, account management, and authentication events | Onboarded | Monitor domain authentication and user account activities. |
| Linux Endpoint | Red Hat Enterprise Linux 9 | 192.168.163.5 | SSH authentication logs, failed login attempts, and system logs | Onboarded | Detect suspicious access attempts and monitor Linux activity. |

## 3. SIEM Platform

| Component | System | IP Address | Role |
|---|---|---|---|
| SIEM Manager | Ubuntu Server 24.04 | 192.168.163.128 | Centralized log collection, analysis, and alert generation |
| SIEM Dashboard | Wazuh Dashboard | 192.168.163.128 | Security monitoring, alert visualization, and investigation |

## 4. Log Source Onboarding Evidence

The following screenshot shows the endpoints successfully connected to the Wazuh SIEM platform.

![Wazuh Connected Agents](../Images/Wazuh-Connected-Agents.png)

## 5. Summary

The lab currently integrates three log sources: Windows 10, Windows Server 2022, and Red Hat Enterprise Linux 9.

All three endpoints are connected to the centralized Wazuh SIEM platform and forward logs for monitoring, analysis, and detection.