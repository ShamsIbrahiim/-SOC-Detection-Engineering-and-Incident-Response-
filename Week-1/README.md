# Week 1 – SIEM Architecture & Log Onboarding

## 1. Overview

The first week focuses on designing and preparing a centralized Security Information and Event Management (SIEM) environment using Wazuh.

The objective is to identify the available log sources, connect Windows and Linux endpoints to the SIEM platform, verify log collection, and document the extracted fields and proposed retention strategy.

## 2. SIEM Architecture

The following diagram illustrates the implemented SIEM lab architecture, including the three onboarded log sources and the centralized Wazuh platform.

![SIEM Architecture](../Images/SIEM-Architecture.png)

### Log Collection Workflow

**Windows & Linux Endpoints → Wazuh Agents → Wazuh SIEM Manager → Log Analysis & Detection → Security Alerts → SOC Investigation & Triage**

## 3. Lab Environment

| Component | System | Role |
|---|---|---|
| SIEM Manager | Ubuntu Server 24.04 | Centralized log collection and analysis |
| Windows Endpoint | Windows 10 | Endpoint monitoring |
| Identity Infrastructure | Windows Server 2022 | Active Directory and DNS |
| Linux Endpoint | Red Hat Enterprise Linux 9 | Linux system and authentication monitoring |
| Virtualization | VMware Workstation Pro 17 | Virtual lab environment |

## 4. Week 1 Deliverables

The following documents contain the implementation details and evidence for this week's activities.

| Document | Description |
|---|---|
| [Data Source Inventory](Data-Source-Inventory.md) | Identifies the onboarded systems, IP addresses, log types, and their purposes. |
| [Log Onboarding Evidence](Log-Onboarding-Evidence.md) | Provides evidence of log reception from Windows and Linux endpoints. |
| [Normalized Field Mapping](Normalized-Field-Mapping.md) | Documents the structured fields extracted from the collected events. |
| [Log Retention Plan](Log-Retention-Plan.md) | Defines the proposed log retention periods and storage strategy. |
| [Action Plan](Action-Plan.md) | Summarizes the completed activities, implementation results, and evidence. |

## 5. Implementation Summary

- Designed the SIEM architecture.
- Installed and configured Wazuh 4.14.8.
- Connected three endpoint agents to the Wazuh manager.
- Verified Windows Application and Security event collection.
- Verified Linux SSH/PAM authentication log collection.
- Documented normalized fields and the proposed retention strategy.

## 6. Week 1 Outcome

A centralized Wazuh SIEM environment was successfully deployed, and three log sources were onboarded and verified.

The environment is ready for Week 2: **Correlation Rules & Detection Use Cases**.