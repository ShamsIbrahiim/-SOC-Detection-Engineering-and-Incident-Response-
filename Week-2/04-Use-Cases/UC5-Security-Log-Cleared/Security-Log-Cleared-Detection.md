# Use Case 5: Windows Security Log Cleared Detection

## 1. Objective

Detect attempts to clear the Windows Security event log, which may indicate anti-forensic activity intended to remove evidence of suspicious actions.

## 2. Attack Simulation

The scenario was tested on the Windows Domain Controller (`PDC2022`) using an Administrator account.

**Command:**

```cmd
wevtutil cl Security
```

This command clears the Windows Security event log.

| Field | Value |
|---|---|
| Target Host | `PDC2022` |
| Domain | `test.local` |
| Executed By | Administrator |
| Event ID | `1102` |

**Attack Simulation Evidence:**

![Windows Security Log Clearing Command](Images/Rule.png)

## 3. Wazuh Detection

Wazuh's built-in rule detected the Windows Security audit log clearing event.

| Field | Value |
|---|---|
| Rule ID | `63103` |
| Description | The audit log was cleared |
| Level | 5 |
| Event ID | `1102` |
| Host | `PDC2022.test.local` |
| Account | Administrator |
| Logon ID | `0xD9BAB` |
| MITRE Technique | `T1070` – Indicator Removal |
| MITRE Tactic | Defense Evasion |

**Detection Evidence:**

![Windows Security Log Cleared Event](Images/Alert.png)

## 4. MITRE ATT&CK Mapping

The activity is mapped to MITRE ATT&CK technique `T1070` – Indicator Removal, under the Defense Evasion tactic.

![MITRE ATT&CK Mapping](Images/Mitre.png)

## 5. Analyst Investigation Notes

After detecting Event ID `1102`, the following investigation steps should be considered:

- Review the account that performed the log-clearing operation.
- Correlate the Logon ID (`0xD9BAB`) with related Event ID `4624` records to identify the associated logon session and source IP, when available.
- Review security events preceding the log-clearing activity for suspicious behavior.
- Treat unexpected Security log clearing as a high-priority event pending investigation.

## 6. Status

**Completed** – Wazuh successfully detected the Windows Security audit log clearing activity through its built-in rule and provided event details for further investigation.