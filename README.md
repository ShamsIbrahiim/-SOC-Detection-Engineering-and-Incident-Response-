# SIEM Detection Engineering, Alert Triage & SOC Operations

## 1. Project Overview

This project focuses on designing and implementing a centralized SIEM environment using **Wazuh** to simulate Security Operations Center (SOC) activities in a medium-sized organization.

The project covers security log collection, detection engineering, alert monitoring, incident investigation, threat intelligence, and AI-assisted SOC operations.

## 2. Project Objectives

- Design a centralized SIEM architecture.
- Collect and monitor security logs from Windows and Linux endpoints.
- Develop and test security detection rules.
- Investigate and triage security alerts.
- Build SOC dashboards and define operational metrics.
- Apply threat intelligence and MITRE ATT&CK mapping.
- Design SOAR playbooks and AI-assisted investigation workflows.

## 3. SIEM Architecture

The lab uses three integrated log sources connected to a centralized Wazuh SIEM platform.

![SIEM Architecture](Images/SIEM-Architecture.png)

### Log Collection Workflow

**Windows & Linux Endpoints → Wazuh Agents → Wazuh SIEM Manager → Log Analysis & Detection → Security Alerts → SOC Investigation & Triage**

## 4. Lab Environment

| Component | Role |
|---|---|
| Ubuntu Server 24.04 | Wazuh SIEM Manager |
| Windows Server 2022 | Active Directory & DNS |
| Windows 10 | Windows Endpoint |
| Red Hat Enterprise Linux 9 | Linux Endpoint |
| VMware Workstation Pro 17 | Virtualization Platform |

## 5. Tools & Technologies

- Wazuh SIEM
- VMware Workstation Pro 17
- Windows Server 2022
- Windows 10
- Red Hat Enterprise Linux 9
- Kali Linux
- MITRE ATT&CK
- Ollama

## 6. Project Timeline

### Week 1 – SIEM Architecture & Log Onboarding
Design the SIEM architecture, identify log sources, onboard endpoints, and document normalized fields and log retention.

### Week 2 – Correlation Rules & Detection Use Cases
Develop and test detection rules for brute force, suspicious logins, lateral movement, persistence, and data exfiltration.

### Week 3 – Dashboards, Metrics & Alert Triage
Build SOC dashboards, define operational metrics, investigate alerts, and document triage and escalation procedures.

### Week 4 – Threat Intelligence, SOAR & AI-Assisted SOC Workflow
Enrich indicators of compromise, map detections to MITRE ATT&CK, design SOAR playbooks, and integrate AI-assisted alert analysis.

