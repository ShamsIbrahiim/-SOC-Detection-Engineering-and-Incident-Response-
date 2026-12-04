# AI-Assisted SOC Triage Using Ollama

## 1. Objective

Explore the use of a locally hosted Large Language Model (LLM) to assist SOC analysts in understanding security alerts, summarizing detection data, and suggesting defensive response actions.

## 2. Environment Setup

Ollama was installed locally on the Wazuh Server running Ubuntu.

| Component | Configuration |
|---|---|
| Platform | Ubuntu Server |
| AI Framework | Ollama |
| Model | llama3.2:1b |
| Model Size | Approximately 1.3 GB |
| Use Case | AI-Assisted Security Alert Triage |

### Installation and Model Setup

Ollama was installed using the official installation script.

The lightweight `llama3.2:1b` model was downloaded to minimize resource consumption alongside the existing Wazuh stack.

## 3. Issue Encountered

During the initial testing, the model refused some prompts containing terms such as "attack" and "brute force attack" combined with technical IOC details.

The model interpreted these requests as potentially facilitating malicious activity rather than analyzing a defensive security alert.

### Resolution

The prompt was rephrased to explicitly establish a defensive SOC analyst context.

Instead of describing attack techniques directly, the prompt was framed as an internal security monitoring alert requiring investigation and defensive recommendations.

## 4. Working Prompt

The following prompt pattern was used successfully:

```text
As a defensive cybersecurity SOC analyst reviewing a detection log from our own monitoring system, explain in simple terms what this alert means and what defensive action should be taken: [alert description in neutral/factual terms]
```

## 5. Alert Analysis and Testing

A sample alert describing repeated failed login attempts from one IP address targeting a single user account on an internal Windows machine was provided to the model.

The model generated an analyst-readable response containing three main sections:

### 5.1 Alert Explanation

The model explained that repeated unsuccessful login attempts from one IP address against a specific Windows account may indicate suspicious authentication activity.

### 5.2 Possible Causes

The model identified several possible explanations:

- Remote access abuse.
- Malware or ransomware activity.
- Potential insider threat.

These were presented as possible causes requiring further investigation, not confirmed findings.

### 5.3 Recommended Defensive Actions

The model suggested the following actions:

1. Verify the user's identity and confirm whether the login attempts were legitimate.
2. Review network traffic between the source IP and the internal Windows machine.
3. Consider IP address filtering and user account restrictions.
4. Review firewall rules and suspicious incoming connections.
5. Monitor repeated failed login attempts.
6. Ensure Windows systems are updated with the latest security patches.
7. Conduct further investigation if suspicious activity continues.

## 6. Evidence

The following screenshot shows the local Ollama execution and the generated AI-assisted alert analysis.

![Ollama AI-Assisted Alert Investigation](Images/ollama-investigation.png)

## 7. Results and Validation

The AI-assisted triage workflow was successfully tested locally.

The experiment demonstrated that Ollama can:

- Interpret raw security alert descriptions.
- Explain suspicious authentication activity in simple language.
- Identify possible causes requiring investigation.
- Generate structured defensive recommendations.

The test demonstrated the feasibility of using a locally hosted AI model to support SOC alert triage.

## 8. Security and Privacy Considerations

Running Ollama locally provides an option for AI-assisted analysis without relying on an external AI API for this experiment.

However, AI-generated explanations and recommendations must be reviewed by a SOC analyst before taking any response action.

## 9. Conclusion

This experiment demonstrated how a lightweight locally hosted LLM can support SOC operations by transforming security alert descriptions into understandable explanations and actionable defensive recommendations.

The workflow provides a foundation for future AI-assisted alert analysis and SOC investigation improvements.