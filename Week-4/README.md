# Week 4 – Advanced SOC Activities

## 1. Overview

This phase focuses on advanced Security Operations Center (SOC) activities, including MITRE ATT&CK detection coverage mapping, SOAR incident response planning, and AI-assisted alert triage.

The objective is to organize the implemented detection capabilities, document structured incident response workflows, and explore how locally hosted AI models can support security analysts.

## 2. Objectives

- Map implemented detection use cases to the MITRE ATT&CK framework.
- Identify detection coverage and areas requiring improvement.
- Design a structured phishing incident response playbook.
- Explore AI-assisted security alert analysis using Ollama.
- Prepare a final report summarizing the complete project.

## 3. Deliverables

### 3.1 MITRE ATT&CK Coverage Mapping

**File:** [MITRE ATT&CK Coverage Map](01-MITRE-ATTACK/MITRE-ATTACK-Coverage-Map.md)

This document maps selected detection use cases to MITRE ATT&CK techniques and their corresponding Wazuh detection rules.

The coverage analysis includes:

- 5 Use Cases
- 7 Distinct Techniques
- 6 Tactics
- Identified coverage gaps: Lateral Movement and Exfiltration.

### 3.2 SOAR – Phishing Response Playbook

**File:** [Phishing Response Playbook](02-SOAR-Playbooks/Phishing-Response-Playbook.md)

A documented response workflow for handling suspicious Office processes, PowerShell execution, and potentially malicious attachments.

The playbook covers:

- Initial alert assessment.
- Endpoint isolation.
- Process investigation.
- IOC extraction and enrichment.
- Containment and escalation.
- Incident documentation and closure.

**Workflow Diagram:**

![SOAR Phishing Response Workflow](02-SOAR-Playbooks/Images/mermaid-diagram.png)

**Implementation Note:** This deliverable represents a response design. Full SOAR automation was not deployed or validated.

### 3.3 AI-Assisted SOC Triage Using Ollama

**File:** [Ollama AI-Assisted Triage](03-AI-Assisted-SOC/Ollama-AI-Assisted-Triage.md)

A local AI-assisted triage experiment using Ollama and the `llama3.2:1b` model on the Ubuntu Wazuh Server.

The experiment explored how a local LLM can assist with:

- Explaining security alerts.
- Identifying possible causes.
- Summarizing suspicious activities.
- Suggesting defensive investigation steps.

**Experiment Evidence:**

![Ollama AI-Assisted Investigation](03-AI-Assisted-SOC/Images/ollama-investigation.png)

**Implementation Note:** The experiment was tested manually. Automatic integration between Ollama and Wazuh was not implemented.

### 3.4 Final Project Report

**File:** [Final SOC Operations Report](04-Final-Report/Final-SOC-Operations-Report.md)

The final report summarizes the complete project, including:

- SIEM architecture and log onboarding.
- Detection engineering and security use cases.
- SOC dashboard and operational KPIs.
- Alert investigation and triage.
- MITRE ATT&CK coverage mapping.
- SOAR response planning.
- AI-assisted SOC triage.
- Project challenges and future improvements.

## 4. Key Outcomes

By completing this phase:

- Detection coverage was documented using MITRE ATT&CK.
- A structured phishing response playbook was designed.
- A local AI model was tested for security alert analysis.
- The project's activities and outcomes were consolidated into a final report.

## 5. Future Improvements

- Expand detection coverage for lateral movement and data exfiltration.
- Develop additional Linux detection use cases.
- Implement and validate SOAR automation.
- Explore automated AI-assisted alert analysis.
- Improve detection correlation and SOC operational metrics.

## 6. Project Structure

```text
Week-4/
├── README.md
├── 01-MITRE-ATTACK/
│   └── MITRE-ATTACK-Coverage-Map.md
├── 02-SOAR-Playbooks/
│   ├── Phishing-Response-Playbook.md
│   └── Images/
│       └── mermaid-diagram.png
├── 03-AI-Assisted-SOC/
│   ├── Ollama-AI-Assisted-Triage.md
│   └── Images/
│       └── ollama-investigation.png
└── 04-Final-Report/
    └── Final-SOC-Operations-Report.md
```