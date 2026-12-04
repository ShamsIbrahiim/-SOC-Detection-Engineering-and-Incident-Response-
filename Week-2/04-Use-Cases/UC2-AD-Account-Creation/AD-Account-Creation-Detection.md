# Use Case 2: Active Directory Account Creation Detection

## 1. Objective

Detect newly created Active Directory accounts and identify suspicious behavior when a newly created account logs on shortly after its creation.

## 2. Attack Simulation

A new domain user account was created on the Windows Domain Controller to test account creation detection.

| Field | Value |
|---|---|
| Target | Windows Server 2022 – Domain Controller |
| Domain | `test.local` |
| Event ID | `4720` |
| Test Account | `final_check` |

**Evidence – Account Creation:**

![AD Account Creation](Images/DC-user.png)

## 3. Baseline Detection – Default Wazuh Rule

Wazuh's default rule detects user account creation or enablement events.

| Field | Value |
|---|---|
| Rule ID | `60109` |
| Description | User account enabled or created |
| Level | 8 |
| Event ID | `4720` |
| MITRE Technique | `T1098` – Account Manipulation |
| MITRE Tactic | Persistence |

**Baseline Event Evidence:**

![Account Creation Event](Images/event.png)

## 4. Custom Correlation Rule

A custom correlation rule was implemented to identify a newly created account that logs on shortly after creation.

**Configuration file:** `/var/ossec/etc/rules/local_rules.xml`

```xml
<rule id="100002" level="12" frequency="2" timeframe="600">
  <if_sid>60106,92652</if_sid>
  <if_matched_sid>60109</if_matched_sid>
  <same_field>win.eventdata.targetUserName</same_field>
  <description>Suspicious: New account logged on shortly after creation - possible persistence/backdoor account</description>
  <mitre>
    <id>T1136</id>
  </mitre>
  <group>account_creation_anomaly,</group>
</rule>
```

**Custom Rule Evidence:**

![Custom Account Creation Correlation Rule](Images/Rule.png)

## 5. Rule Testing and Final Detection

The rule was tested by creating the account `final_check` and generating a subsequent logon event within the configured correlation window.

| Field | Value |
|---|---|
| Rule ID | `100002` |
| Alert Level | 12 |
| Correlation Frequency | 2 |
| Timeframe | 600 seconds |
| Account | `final_check` |
| MITRE Technique | `T1136` – Create Account |
| MITRE Tactic | Persistence |

**Rule Testing Evidence:**

![Custom Rule Test](Images/Test-Rule.png)

**Final Alert Evidence:**

![Final Account Creation Alert](Images/Alert.png)

## 6. Status

**Completed** – The default account creation detection was validated, and a custom correlation rule was implemented to identify a newly created account that logs on shortly afterward.