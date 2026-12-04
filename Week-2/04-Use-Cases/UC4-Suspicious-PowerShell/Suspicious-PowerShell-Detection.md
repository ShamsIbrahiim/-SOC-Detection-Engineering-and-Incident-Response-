# Use Case 4: Suspicious PowerShell Execution Detection

## 1. Objective

Detect suspicious PowerShell activity, including encoded commands and potentially malicious script execution, using Windows PowerShell logging and Wazuh SIEM.

## 2. Logging Configuration

PowerShell Script Block Logging was enabled through Group Policy, and the Wazuh agent was configured to collect events from the `Microsoft-Windows-PowerShell/Operational` channel.

The logging configuration is documented separately in [PowerShell Script Block Logging](../../03-PowerShell-Logging/PowerShell-Script-Block-Logging.md).

## 3. Attack Simulation

A Base64-encoded PowerShell command was generated and executed to simulate suspicious script execution.

**Command:**

```powershell id="v7p4j2"
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes('IEX "calc.exe"'))
powershell.exe -EncodedCommand $encoded
```

The decoded command was:

```powershell id="k3q6w9"
IEX "calc.exe"
```

**Attack Simulation Evidence:**

![Encoded PowerShell Command Execution](Images/test-open-service.png)

## 4. Windows Event Logging

PowerShell Script Block Logging captured the executed script content in Windows Event ID `4104`, allowing the command to be inspected through the event log.

**Event ID 4104 Evidence:**

![PowerShell Event ID 4104](Images/Event%20ID%204104.png)

## 5. Wazuh Detection

Wazuh collected the PowerShell Operational events and generated an alert for the suspicious PowerShell execution.

| Field | Value |
|---|---|
| Rule ID | `91837` |
| Description | PowerShell executed "Get-Content -Stream or Invoke-Expression". Possible string execution as code |
| Level | 4 |
| Event ID | `4104` |
| Detected Command | `IEX "calc.exe"` |
| MITRE Technique | `T1059.001` – PowerShell |
| MITRE Tactic | Execution |

**Wazuh Agent Configuration Evidence:**

![Wazuh PowerShell Log Collection Configuration](Images/Edit-ossec-file.png)

**Wazuh Alert Evidence:**

![Suspicious PowerShell Detection Alert](Images/test-alert.png)

## 6. Additional Detection Observation

During testing, Wazuh rule `91816` also detected PowerShell activity related to querying system environment information. This activity was associated with MITRE technique `T1082` – System Information Discovery.

This observation highlights the importance of reviewing alert context to distinguish suspicious behavior from legitimate system activity, such as security configuration assessments.

## 7. Analyst Notes

- Script Block Logging provided visibility into the executed PowerShell content.
- The encoded command was identified through the captured script block.
- Wazuh detected the Invoke-Expression activity using its built-in rule.
- The alert should be investigated in context before determining whether the activity is malicious.

## 8. Status

**Completed** – PowerShell logging and Wazuh event collection successfully captured and detected the tested suspicious PowerShell execution.