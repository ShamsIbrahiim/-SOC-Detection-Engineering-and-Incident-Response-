# Week 1 – Action Plan

## 1. Objective

Design and prepare a centralized SIEM environment using Wazuh, identify the available log sources, and onboard Windows and Linux endpoints for centralized log collection.

## 2. Completed Activities

| Activity | Implementation | Status |
|---|---|---|
| SIEM Architecture Design | Designed the architecture of the Wazuh SIEM lab. | Completed |
| SIEM Deployment | Installed Wazuh 4.14.8 on Ubuntu Server 24.04. | Completed |
| Log Source Identification | Identified Windows 10, Windows Server 2022, and Red Hat Enterprise Linux 9 as log sources. | Completed |
| Agent Deployment | Installed and connected Wazuh agents to the SIEM manager. | Completed |
| Windows Log Collection | Verified the reception of Windows Application and Security events. | Completed |
| Linux Log Collection | Verified the reception of SSH/PAM authentication logs. | Completed |
| Field Mapping | Documented relevant fields extracted from collected logs. | Completed |
| Retention Planning | Prepared a proposed log retention strategy. | Completed |

## 3. Implementation Results

- Successfully deployed a centralized Wazuh SIEM platform.
- Connected three endpoints to the Wazuh manager.
- Verified log reception from Windows and Linux systems.
- Identified relevant fields for security monitoring and investigation.
- Documented the proposed log retention strategy.

## 4. Deliverables

- SIEM Architecture Diagram
- Data Source Inventory
- Connected Agents Evidence
- Log Onboarding Evidence
- Normalized Field Mapping
- Log Retention Plan

## 5. Implementation Evidence

The following documents and screenshots provide evidence of the implemented SIEM environment.

### SIEM Architecture

[View SIEM Architecture Diagram](../Images/SIEM-Architecture.png)

### Connected Wazuh Agents

[View Connected Agents Screenshot](../Images/Wazuh-Connected-Agents.png)

### Log Onboarding Evidence

[View Log Onboarding Evidence](Log-Onboarding-Evidence.md)

### Data Source Inventory

[View Data Source Inventory](Data-Source-Inventory.md)

## 6. Outcome

The SIEM lab environment is operational, and the three onboarded endpoints are forwarding logs to the centralized Wazuh platform.

The environment is prepared for the next phase: Detection Engineering and Correlation Rules.