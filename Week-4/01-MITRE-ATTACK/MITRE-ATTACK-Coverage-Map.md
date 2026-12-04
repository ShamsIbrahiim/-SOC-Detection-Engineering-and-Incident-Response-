# MITRE ATT&CK Coverage Mapping

## 1. Objective

Map the implemented SIEM detection use cases to the MITRE ATT&CK framework to evaluate detection coverage and identify areas requiring future improvement.

## 2. Detection Coverage

| Tactic | Technique ID | Technique Name | Detected By |
|---|---|---|---|
| Credential Access | T1110 | Brute Force | UC1 – Rule 100001 |
| Persistence | T1136 | Create Account | UC2 – Rule 100002 |
| Persistence | T1098 | Account Manipulation | UC2 – Rule 60109 |
| Privilege Escalation / Defense Evasion | T1484 | Domain Policy Modification | UC5 – Rule 60159 |
| Execution | T1059.001 | PowerShell | UC6 – Rule 91837 |
| Discovery | T1082 | System Information Discovery | UC6 – Rule 91816 |
| Defense Evasion | T1070 | Indicator Removal | UC7 – Rule 63103 |

## 3. Coverage Summary

The implemented detection capabilities cover:

- **5 Use Cases**
- **7 distinct MITRE ATT&CK Techniques**
- **6 Tactics**

This demonstrates detection coverage across multiple stages of a typical attack lifecycle, including credential access, persistence, execution, discovery, privilege escalation, and defense evasion.

## 4. Coverage Gaps

The following areas are not yet covered:

- **Lateral Movement:** Additional detection capabilities are required.
- **Exfiltration:** Data exfiltration detection is not currently implemented.

These gaps are acknowledged and deferred for future development, including Linux use cases (UC3 and UC4) and additional correlation rules.

## 5. Conclusion

Mapping the implemented detection rules to MITRE ATT&CK provides visibility into the project's current detection capabilities and highlights areas for future improvement.

The mapping establishes a foundation for evaluating detection coverage and expanding the SIEM monitoring capabilities.