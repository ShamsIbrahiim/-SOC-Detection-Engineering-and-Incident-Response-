# Use Case 3: Windows Privilege Escalation Detection

## 1. Objective

Detect unauthorized privilege escalation by identifying when a user account is added to a privileged Active Directory group, such as Domain Admins.

## 2. Attack Simulation

The scenario simulates an attacker using a compromised Administrator session to add a lower-privileged account to the Domain Admins group.

| Field | Value |
|---|---|
| Target | Windows Server 2022 – Domain Controller |
| Hostname | `PDC2022` |
| Domain | `test.local` |
| User Added | `final_check` |
| Privileged Group | `Domain Admins` |
| Event ID | `4728` |

**Command:**

```cmd
net group "Domain Admins" final_check /add /domain
```

**Attack Simulation Evidence:**

![Adding User to Domain Admins](Images/Add-Admin-User.png)

Additional evidence of account creation and privilege assignment:

![User Creation and Privilege Assignment](Images/createUser,AdminPrivillage.png)

## 3. Wazuh Detection

Wazuh's built-in rule detected the addition of a member to the Domain Admins security group. No custom correlation rule was required for this use case.

| Field | Value |
|---|---|
| Rule ID | `60159` |
| Description | Domain Admins Group Changed |
| Level | 12 |
| Event ID | `4728` |
| Group | Domain Admins |
| Added Member | `final_check` |
| Action Performed By | Administrator |
| MITRE Technique | `T1484` – Domain Policy Modification |
| MITRE Tactics | Defense Evasion, Privilege Escalation |

**Detection Evidence:**

![Wazuh Privilege Escalation Event](Images/alerrt.png)

**Additional Alert Evidence:**

![Wazuh Alert Details](Images/alerrt2.png)

## 4. MITRE ATT&CK Mapping

The detected activity is associated with MITRE ATT&CK technique `T1484` – Domain Policy Modification.

![MITRE ATT&CK Mapping](Images/Mitre.png)

## 5. Analyst Notes

- Adding a user to Domain Admins is a high-impact privilege change.
- The event identifies the account added and the account that performed the action.
- The activity should be investigated to confirm whether the privilege assignment was authorized.
- The Wazuh built-in rule generated a high-severity alert without requiring a custom rule.

## 6. Status

**Completed** – Wazuh successfully detected the addition of `final_check` to the Domain Admins group using its built-in detection rule.