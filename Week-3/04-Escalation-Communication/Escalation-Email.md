# Escalation Communication

## Sample Escalation Email – Triage Report #2

**Subject:** [CRITICAL] Suspicious Account Creation & Immediate Logon Detected – PDC2022

**Priority:** Critical (Level 12)  
**Alert ID:** `100002`  
**Detected:** Dec 3, 2026 @ 01:41:19

---

### 1. Summary

A new domain account (`final_check`) was created on the Domain Controller (PDC2022) and successfully logged on via NTLM within seconds of creation.

This pattern is consistent with an attacker establishing persistence via a backdoor account and immediately validating access.

### 2. Evidence

- Event ID `4720` (Account Created) at `01:41:16`, created by: Administrator.
- Event ID `4624` (Logon Success) at `01:41:19`, same account.
- **MITRE ATT&CK:** T1136 (Create Account) / Persistence.

### 3. Immediate Actions Taken

- Account flagged for review.
- No further action executed pending your authorization.

### 4. Requested Action

Please confirm whether this account creation was authorized change-control activity.

If NOT authorized, recommend immediate account disablement and password reset for the Administrator account used to create it.

### 5. Escalation Details

| Field | Value |
|---|---|
| Escalated by | SOC Analyst |
| Escalation Level | Tier 2 / Domain Admin |
| Priority | Critical (Level 12) |

