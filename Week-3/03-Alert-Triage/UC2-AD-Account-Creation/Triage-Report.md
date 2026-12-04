# Triage Report #2 – AD Account Creation + Logon

## 1. Alert Information

| Field | Detail |
|---|---|
| Alert ID / Rule ID | `100002` |
| Date/Time Detected | Dec 3, 2026 @ 01:41:19 |
| Severity | Critical (Level 12) |
| Source | Administrator account (`TEST\Administrator`) |
| Target | PDC2022 (Domain Controller) / New account: `final_check` |

## 2. Alert Description

A new domain user account was created and successfully logged on (NTLM, network logon) within the correlation window — a pattern consistent with an attacker creating a backdoor account for persistence and immediately validating its access.

## 3. MITRE ATT&CK Mapping

**T1136 – Create Account / Persistence**

## 4. Evidence

- Event ID `4720` (Account Created) followed by Event ID `4624` (Logon Success).
- Both events were associated with the same `targetUserName` within 600 seconds.
- `rule.description`: Suspicious: New account created and logged on shortly after.

## 5. Initial Assessment

**True Positive** – Confirmed lab-simulated attack. This would be treated as critical in production.

## 6. Recommended Actions

1. Immediately disable the newly created account.
2. Audit who created it by correlating with the Administrator session's source.
3. Review all actions taken by the account since creation.
4. Reset Administrator credentials if compromise is suspected.

## 7. Incident Status

**Closed** – Simulated exercise; validated correlation logic.