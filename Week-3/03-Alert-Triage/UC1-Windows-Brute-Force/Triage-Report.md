# Triage Report #1 – Windows Brute Force

## 1. Alert Information

| Field | Detail |
|---|---|
| Alert ID / Rule ID | `100001` |
| Date/Time Detected | Nov 30, 2026 @ 08:36:34 |
| Severity | High (Level 10) |
| Source | `192.168.163.131` (Kali Linux) |
| Target | HR-PC01 (Windows Client) |
| Target Account | `socuser` |

## 2. Alert Description

5 failed SMB/NTLM login attempts against user `socuser` from the same source IP within the correlation window, indicating an automated brute-force attack attempt.

## 3. MITRE ATT&CK Mapping

- **Technique:** T1110 – Brute Force
- **Tactic:** Credential Access

## 4. Evidence

- `rule.description`: Multiple Windows login failures from same source IP.
- 5x Event ID `4625` (`STATUS_LOGON_FAILURE`) from `192.168.163.131`.

## 5. Initial Assessment

**True Positive** – Confirmed lab-simulated attack.

## 6. Recommended Actions

1. Block source IP at firewall.
2. Force password reset for `socuser`.
3. Review account lockout policy.
4. Monitor for repeat attempts from the same subnet.

## 7. Incident Status

**Closed** – Simulated exercise; detection logic validated.