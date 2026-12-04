# SOAR Playbook: Suspected Phishing Email / Malicious Attachment Execution

## 1. Objective

Define a structured incident response workflow for suspected phishing emails and malicious attachment execution.

The playbook combines automated response actions, manual analyst investigation, threat intelligence enrichment, containment, and escalation procedures.

## 2. Trigger Conditions

The playbook is triggered by alerts indicating:

- Suspicious PowerShell execution.
- An unexpected process spawned from an Office application (e.g., `winword.exe` → `powershell.exe`).
- An endpoint connecting to a known malicious domain shortly after a user opens an email attachment.

## 3. Workflow Diagram

The following diagram illustrates the proposed phishing incident response workflow, from initial alert detection to investigation, containment, and incident closure.

![SOAR Phishing Response Workflow](Images/mermaid-diagram.png)

## 4. Response Workflow

### Step 1: Alert Trigger

A suspicious process or PowerShell execution alert is generated.

### Step 2: Initial Assessment

Determine whether the source process is an Office application.

- **Yes:** Continue with the suspected phishing response workflow.
- **No:** Follow standard security triage.

### Step 3: Endpoint Investigation

The proposed response actions include:

1. Isolate the affected endpoint from the network.
2. Capture the process tree and command-line information using Wazuh.
3. Extract relevant Indicators of Compromise (IOCs):
   - IP address
   - Domain name
   - File hash

### Step 4: IOC Enrichment

Enrich the extracted IOCs using threat intelligence services:

- AbuseIPDB
- VirusTotal

Determine whether the collected indicators are confirmed malicious.

### Step 5: Incident Decision

**If malicious activity is confirmed:**

The analyst performs full incident response, including:

- Reset affected user credentials.
- Block malicious IOCs at the firewall or email gateway.
- Search the environment for matching IOCs through threat hunting.
- Notify the affected user and management.
- Document the incident and close the ticket.

**If the result is negative or inconclusive:**

- Perform manual analyst review.
- Re-enable network access if the event is confirmed as a false positive.

## 5. Automated Response Actions (Wazuh Active Response)

The proposed automated response actions include:

| Action | Description |
|---|---|
| Endpoint Isolation | Trigger a script to disable the network adapter or apply a restrictive firewall rule on the affected host. |
| Process Termination | Terminate the identified malicious PowerShell process using an Active Response command. |
| Forensic Snapshot | Collect running processes, network connections, and recent file creation events before isolation completes. |

## 6. Manual Analyst Actions

The following tasks require analyst investigation and decision-making:

1. Confirm IOC reputation (hash, domain, or IP) using threat intelligence sources.
2. Interview the affected user to determine what was clicked and when.
3. Search across endpoints for matching IOCs through threat hunting.
4. Reset credentials if credential theft is suspected.
5. Document the complete incident timeline and close the incident ticket.

## 7. Escalation Criteria

Escalate immediately to Tier 2 or the Incident Response Lead if:

- The malicious process attempted lateral movement.
- Domain Administrator or service account credentials were involved.
- Multiple endpoints show the same IOC, indicating possible malware spread.

## 8. Conclusion

This playbook provides a structured approach to handling suspected phishing-related incidents.

It combines endpoint investigation, threat intelligence enrichment, containment recommendations, analyst-driven actions, and escalation procedures.

The workflow establishes a foundation for future SOAR automation and improves consistency in SOC incident response operations.

**Implementation Note:** This document describes the proposed SOAR response workflow. The automated actions represent the planned response design and should not be considered deployed or validated integrations unless supported by implementation evidence.