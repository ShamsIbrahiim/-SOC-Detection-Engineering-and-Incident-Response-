# Final Project Report – SIEM Detection Engineering, Alert Triage & SOC Operations

## Project Documentation Navigation

This section provides direct access to the documentation and deliverables completed throughout the project.

| Project Phase | Main Documentation |
|---|---|
| Week 1 – SIEM Architecture & Log Onboarding | [Week 1 Documentation](../../Week-1/README.md) |
| Week 2 – Detection Engineering & Use Cases | [Week 2 Documentation](../../Week-2/README.md) |
| Week 3 – SOC Operations & Alert Triage | [Week 3 Documentation](../../Week-3/README.md) |
| Week 4 – MITRE ATT&CK Mapping | [MITRE ATT&CK Coverage Map](../01-MITRE-ATTACK/MITRE-ATTACK-Coverage-Map.md) |
| Week 4 – SOAR | [Phishing Response Playbook](../02-SOAR-Playbooks/Phishing-Response-Playbook.md) |
| Week 4 – AI-Assisted SOC | [Ollama AI-Assisted Triage](../03-AI-Assisted-SOC/Ollama-AI-Assisted-Triage.md) |

---

## 1. Executive Summary

This project focuses on building and operating a Security Information and Event Management (SIEM) environment using Wazuh to monitor endpoints, detect suspicious activities, investigate security alerts, and support incident response operations.

The project demonstrates practical Security Operations Center (SOC) workflows, covering SIEM deployment, log collection, detection engineering, alert triage, incident investigation, and response planning.

Throughout the project, Windows and Linux endpoints were connected to a centralized Wazuh environment. Security events were collected and analyzed, and detection scenarios were developed and tested to identify suspicious activities.

The project also explored advanced SOC concepts, including MITRE ATT&CK detection coverage mapping, SOAR playbook design, and AI-assisted alert analysis using a locally hosted Ollama model.

The outcome is a practical SIEM and SOC operations environment that demonstrates the main stages of security monitoring, detection, and investigation.

## 2. Project Objectives

The main objectives of this project were:

- Deploy and configure a centralized SIEM platform using Wazuh.
- Build a virtualized environment for security monitoring and testing.
- Onboard Windows and Linux endpoints.
- Collect and analyze security event logs.
- Configure security auditing and endpoint monitoring.
- Develop and test detection rules for suspicious activities.
- Simulate security events and validate detection capabilities.
- Investigate generated alerts and document findings.
- Map detection use cases to the MITRE ATT&CK framework.
- Design structured incident response playbooks.
- Explore AI-assisted SOC alert analysis using a locally hosted LLM.

## 3. SIEM Architecture and Environment

The project was implemented using VMware Workstation Pro in an isolated virtual network environment.

### 3.1 Infrastructure Components

| Component | Role |
|---|---|
| Ubuntu Server 24.04 | Wazuh SIEM Manager and Dashboard |
| Windows Server 2022 | Active Directory, Domain Controller, and DNS |
| Windows 10 | Monitored Windows Endpoint |
| RHEL 9 | Monitored Linux Endpoint |
| Kali Linux | Security Testing and Attack Simulation |
| Metasploitable 2 | Vulnerable Testing Environment |

### 3.2 SIEM Platform Configuration

- **SIEM Platform:** Wazuh 4.14.8
- **Virtualization:** VMware Workstation Pro 17
- **Network Configuration:** VMware NAT (VMnet8)
- **Log Collection:** Wazuh Agents
- **Monitoring Sources:** Windows Security Events, Windows System Events, and Linux Authentication Logs.

The environment provided a centralized monitoring platform connected to multiple Windows and Linux endpoints.

## 4. Week 1 – SIEM Architecture and Log Onboarding

### 4.1 Objective

The first phase focused on establishing the SIEM infrastructure and preparing the environment for centralized security monitoring.

### 4.2 Implementation

The following activities were completed:

- Deployed Wazuh on Ubuntu Server 24.04.
- Configured the Wazuh Manager and Dashboard.
- Prepared the virtual network environment using VMware NAT.
- Configured Windows Server 2022 as an Active Directory Domain Controller and DNS server.
- Connected the Windows Domain Controller to Wazuh.
- Connected the Windows 10 endpoint to Wazuh.
- Connected the RHEL 9 endpoint to Wazuh.
- Verified agent connectivity and incoming security events.
- Documented log sources, normalized fields, and the log retention plan.

### 4.3 Results

The centralized SIEM environment was established successfully, and the Windows and Linux endpoints were connected to the Wazuh Manager.

Security events from the monitored systems became available for centralized monitoring and subsequent detection engineering activities.

The collected logs provided the foundation for the detection use cases developed in the following phase.

**Phase Outcome:** A functioning centralized SIEM environment with connected Windows and Linux monitoring endpoints.

## 5. Week 2 – Detection Engineering and Security Use Cases

### 5.1 Objective

The second phase focused on preparing endpoint auditing, collecting security-relevant events, and developing detection scenarios for suspicious activities.

### 5.2 Security Logging Configuration

The following logging and monitoring configurations were addressed:

- Windows Audit Policy configuration.
- Sysmon deployment for enhanced endpoint visibility.
- PowerShell Script Block Logging.
- Collection and review of relevant Windows Security and System events.
- Linux authentication log monitoring.

These configurations improved the visibility of security activities across the monitored endpoints.

### 5.3 Detection Engineering Activities

The detection engineering process included:

1. Identifying relevant security events.
2. Reviewing Wazuh rule IDs and event fields.
3. Developing and tuning detection logic.
4. Simulating suspicious activities.
5. Validating alert generation.
6. Reviewing alert severity and MITRE ATT&CK mappings.

### 5.4 Implemented Detection Scenarios

The project covered the following detection scenarios:

| Use Case | Detection Scenario | Platform |
|---|---|---|
| UC1 | Windows Brute Force Detection | Windows |
| UC2 | Account Creation and Account Manipulation | Windows / Active Directory |
| UC3 | Linux SSH Authentication Monitoring | Linux |
| UC4 | Linux Authentication and Suspicious Login Activity | Linux |
| UC5 | Domain Policy Modification | Windows / Active Directory |
| UC6 | Suspicious PowerShell Activity and System Information Discovery | Windows |
| UC7 | Security Log Clearing | Windows |

### 5.5 Custom Detection Logic

A custom correlation rule was developed for repeated Windows authentication failures.

**Custom Rule ID:** `100001`

The rule was designed to identify repeated failed authentication attempts from the same source IP address within a defined time window.

The detection logic used:

- Parent rule: `60122`
- Frequency threshold: 5 events
- Time window: 120 seconds
- Correlation field: Source IP address

The rule was tested using simulated failed authentication activity against the Windows Client.

### 5.6 Results

The phase established the required endpoint logging configurations and developed detection scenarios for Windows and Linux security events.

The custom Windows brute force correlation rule provided additional detection capability beyond the original event-level alerting.

**Phase Outcome:** Security logging configurations and detection scenarios prepared and tested to support SOC monitoring and alert investigation.

## 6. Week 3 – SOC Operations, Alert Triage and Investigation

### 6.1 Objective

The third phase focused on operational SOC activities, including dashboard development, alert monitoring, investigation, threat intelligence enrichment, and escalation documentation.

### 6.2 SOC Operational Dashboard

A SOC operational dashboard was documented to provide visibility into security monitoring and detection performance.

The dashboard documentation covered the following operational metrics:

| KPI | Description |
|---|---|
| MTTD | Mean Time to Detect |
| MTTR | Mean Time to Respond |
| Alert Volume | Total number of generated alerts |
| Alert Severity | Distribution of alerts by severity |
| Detection Performance | Visibility into implemented detection capabilities |

These metrics support operational monitoring and help identify areas requiring improvement.

No numerical performance values are claimed in this report unless supported by recorded measurements.

### 6.3 Alert Triage and Investigation

Security alerts were investigated using the Wazuh Dashboard and collected event data.

The investigation process included:

- Identifying the affected endpoint.
- Reviewing source IP addresses and targeted accounts.
- Examining Windows Event IDs and Linux authentication details.
- Understanding the suspicious activity.
- Identifying possible attack techniques.
- Assessing alert severity and potential impact.
- Documenting investigation findings and recommended actions.

### 6.4 Windows Brute Force Investigation

A Windows brute force scenario was simulated using NetExec from Kali Linux against the Windows Client.

The investigation focused on:

- Reviewing repeated failed authentication events.
- Identifying the source IP address.
- Examining the targeted account.
- Reviewing the relevant Windows authentication event details.
- Validating the custom correlation rule.
- Documenting the alert and investigation findings.

A dedicated triage report was created to record the alert information, investigation results, and recommended defensive actions.

### 6.5 Additional SOC Activities

The phase also included:

- Investigation reports for selected security use cases.
- Escalation communication documentation.
- IOC enrichment documentation using threat intelligence resources.
- Documentation of operational monitoring and investigation workflows.

### 6.6 Results

This phase established documented SOC workflows for monitoring, investigating, and communicating security incidents.

The triage reports provided structured investigation records, while the dashboard and KPI documentation supported operational visibility.

**Phase Outcome:** Documented SOC operational monitoring, alert triage, investigation, and escalation workflows.

## 7. Week 4 – Advanced SOC Activities

The final technical phase focused on improving detection visibility, organizing incident response procedures, and exploring AI-assisted security analysis.

### 7.1 MITRE ATT&CK Coverage Mapping

The implemented detection capabilities were mapped to the MITRE ATT&CK framework to identify the techniques covered by the project's detection use cases.

#### Coverage Summary

- **5 Use Cases**
- **7 Distinct Techniques**
- **6 Tactics**

#### Mapped Techniques

| Technique ID | Technique Name | Detection Rule |
|---|---|---|
| T1110 | Brute Force | 100001 |
| T1136 | Create Account | 100002 |
| T1098 | Account Manipulation | 60109 |
| T1484 | Domain Policy Modification | 60159 |
| T1059.001 | PowerShell | 91837 |
| T1082 | System Information Discovery | 91816 |
| T1070 | Indicator Removal | 63103 |

#### Identified Coverage Gaps

The mapping identified areas requiring additional detection development:

- Lateral Movement.
- Exfiltration.

Additional Linux detection coverage and improvements to existing detection logic were also identified as future development opportunities.

**Result:** The MITRE ATT&CK mapping provided a structured overview of the implemented detection coverage and highlighted areas for improvement.

### 7.2 SOAR – Phishing Response Playbook

A phishing response playbook was designed to establish a structured workflow for handling suspicious Office processes, PowerShell execution, and potentially malicious attachments.

#### Proposed Workflow

1. Alert triggering.
2. Initial process assessment.
3. Endpoint isolation.
4. Process tree and command-line investigation.
5. IOC extraction.
6. Threat intelligence enrichment using AbuseIPDB and VirusTotal.
7. Incident decision and analyst investigation.
8. Containment and escalation.
9. Incident documentation and closure.

#### Response Activities

The playbook distinguishes between proposed automated response actions and manual analyst activities.

**Proposed automated actions:**

- Endpoint isolation.
- Malicious process termination.
- Forensic data collection.

**Manual analyst activities:**

- IOC validation.
- User investigation.
- Threat hunting.
- Credential resets when required.
- Incident documentation and closure.

**Implementation Status:** The phishing response playbook represents a documented response design. Full SOAR automation and deployment of the proposed response actions were not implemented as part of this project.

**Result:** A structured phishing incident response workflow was documented to support consistent investigation and response activities.

### 7.3 AI-Assisted SOC Triage Using Ollama

A local AI-assisted triage experiment was conducted using Ollama on the Ubuntu Wazuh Server.

#### Environment

| Component | Configuration |
|---|---|
| AI Framework | Ollama |
| Model | llama3.2:1b |
| Model Size | Approximately 1.3 GB |
| Platform | Ubuntu Server |

#### Experiment

A sample security alert describing repeated failed login attempts from one IP address targeting one user account was provided to the local model.

The model generated a structured analysis containing:

- Alert explanation in simple language.
- Possible root causes.
- Recommended defensive actions.

#### Challenge and Resolution

Initially, the model refused some prompts containing attack-related terminology and technical IOC details.

This issue was addressed by rephrasing the prompt to establish a defensive SOC analyst context and explicitly describe the task as internal security alert analysis.

#### Results

The experiment demonstrated that a locally hosted LLM can assist with:

- Understanding security alerts.
- Summarizing suspicious activity.
- Identifying possible causes.
- Suggesting defensive investigation steps.

The generated recommendations remain subject to human analyst validation.

**Implementation Status:** The local AI-assisted triage experiment was tested manually. Automatic integration between Ollama and Wazuh was not implemented.

**Result:** The experiment demonstrated the potential of local AI models to support analysts during alert interpretation and investigation.

## 8. Project Challenges and Lessons Learned

Several technical challenges were encountered during the project.

### 8.1 SIEM and Endpoint Configuration

- Configuring and connecting multiple Wazuh agents.
- Troubleshooting endpoint connectivity.
- Verifying successful log collection from Windows and Linux systems.

### 8.2 Detection Engineering

- Understanding Windows Security Event IDs and event fields.
- Developing and validating custom detection rules.
- Troubleshooting rule conditions and correlation logic.
- Simulating suspicious activities to validate detection behavior.

### 8.3 SOC Investigation

- Analyzing authentication failures and suspicious activities.
- Identifying relevant event information.
- Reviewing alert context and documenting investigation findings.

### 8.4 AI-Assisted Analysis

- Adjusting AI prompts to obtain useful defensive analysis.
- Evaluating generated recommendations.
- Understanding the importance of human validation when using AI-generated security analysis.

These challenges provided practical experience in SIEM administration, endpoint monitoring, detection engineering, troubleshooting, and SOC investigation workflows.

## 9. Future Improvements

The following improvements were identified for future development:

- Expand detection coverage for lateral movement and data exfiltration.
- Develop additional Linux detection use cases.
- Improve existing correlation rules and detection logic.
- Integrate threat intelligence enrichment into the monitoring workflow.
- Implement and validate Wazuh Active Response integrations.
- Expand AI-assisted alert analysis.
- Investigate possible integration between Ollama and the SIEM workflow.
- Improve SOC dashboard metrics and operational reporting.
- Continue tuning detection rules to improve alert quality and reduce false positives.

## 10. Final Conclusion

This project provided practical experience in building and operating a centralized SIEM environment using Wazuh.

It covered the main stages of SOC operations, starting with infrastructure deployment and log collection, followed by detection engineering, alert monitoring, investigation, and response planning.

The project also demonstrated the importance of structured alert triage, detection validation, and MITRE ATT&CK mapping in understanding security monitoring capabilities.

In addition, the phishing response playbook provided a documented incident response design, while the Ollama experiment explored the potential of locally hosted AI models to support security analysts.

Overall, the project established a practical foundation in SIEM operations, security monitoring, detection engineering, alert investigation, and incident response, while identifying opportunities for future improvement and expansion.