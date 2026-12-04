# Windows Advanced Audit Policy Configuration

## 1. Objective

Configure Windows Advanced Audit Policies through Group Policy to enable security event collection on the Domain Controller and support SOC monitoring, detection engineering, and incident investigation.

## 2. Environment

- **Operating System:** Windows Server 2022
- **Hostname:** PDC2022
- **Domain:** test.local
- **Group Policy Object:** SOC-Audit-Policy
- **Target:** Domain Controller

## 3. GPO Creation and Configuration

A dedicated Group Policy Object named `SOC-Audit-Policy` was created to manage Windows security auditing settings.

![SOC-Audit-Policy GPO Creation](Images/GPO4.png)

The following configuration path was used:

`Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies`

![Advanced Audit Policy Configuration](Images/GPO5.png)

## 4. Configured Audit Subcategories

A total of 11 audit subcategories were configured with both Success and Failure auditing.

| # | Audit Subcategory | Purpose |
|---|---|---|
| 1 | Audit Credential Validation | Logs credential validation attempts. |
| 2 | Audit Kerberos Authentication Service | Logs Kerberos authentication ticket-granting ticket (TGT) requests. |
| 3 | Audit Kerberos Service Ticket Operations | Logs Kerberos service ticket requests. |
| 4 | Audit Other Account Logon Events | Logs other account logon-related activities. |
| 5 | Audit User Account Management | Logs account creation, modification, deletion, enable/disable, and password changes. |
| 6 | Audit Security Group Management | Logs security group modifications and membership changes. |
| 7 | Audit Logon | Logs successful and failed logon attempts. |
| 8 | Audit Logoff | Logs user session termination events. |
| 9 | Audit Account Lockout | Logs account lockout events. |
| 10 | Audit Audit Policy Change | Logs modifications to audit policies. |
| 11 | Audit Security System Extension | Logs security-related system extension registration events. |

### Configuration Evidence

**Authentication and Kerberos Auditing**

![Credential Validation](Images/GPO6.png)

![Kerberos Authentication Service](Images/GPO7.png)

![Kerberos Service Ticket Operations](Images/GPO8.png)

![Other Account Logon Events](Images/GPO9.png)

**Account and Security Group Management**

![User Account Management](Images/GPO10.png)

![Security Group Management](Images/GPO11.png)

**Logon and Session Auditing**

![Logon Auditing](Images/GPO12.png)

![Logoff Auditing](Images/GPO13.png)

![Account Lockout Auditing](Images/GPO14.png)

**Security Configuration Monitoring**

![Audit Policy Change](Images/GPO15.png)

![Security System Extension](Images/GPO16.png)

For each of the 11 subcategories, the `Configure the following audit events` option was enabled, followed by selecting both `Success` and `Failure`.

## 5. Advanced Audit Policy Enforcement

The policy setting below was enabled to ensure that Advanced Audit Policy settings take precedence over basic audit policy settings.

![Advanced Audit Policy Enforcement](Images/GPO17.png)

## 6. Command Line Auditing

Command-line auditing was enabled to capture process execution details for security monitoring and investigation.

**Group Policy path:**

`Computer Configuration > Policies > Administrative Templates > System > Audit Process Creation`

**Setting:**

`Include command line in process creation events` → Enabled

![Include Command Line in Process Creation Events](Images/GPO18.png)

### Troubleshooting and Resolution

Initially, Event ID 4688 was not generated as expected, and the Process Command Line field was empty.

The issue was traced to the missing `Audit Process Creation` subcategory under Advanced Audit Policy Configuration.

**Resolution:**

- Enabled `Audit Process Creation` under `Detailed Tracking`.
- Configured Success auditing.
- Executed `gpupdate /force`.
- Repeated the process creation test.

## 7. Audit Policy Verification

The configured audit policies were verified on the Domain Controller (PDC2022).

The following commands were executed:

```powershell
gpupdate /force
auditpol /get /category:*
```

The verification confirmed that the configured audit subcategories were active with their intended Success and Failure settings.

![Audit Policy Verification](Images/GPO21.png)

![Audit Policy Verification - Continued](Images/GPO22.png)

Other audit subcategories, including Object Access, Privilege Use, and DS Access, remained unconfigured for this implementation phase.

## 8. Event ID 4688 Verification

After enabling Audit Process Creation and command-line logging, Event ID 4688 was successfully generated with the process command-line information populated.

![Event ID 4688 with Process Command Line](Images/GPO23.png)

This confirmed that process creation auditing and command-line logging were functioning as intended.

## 9. Final Configuration Summary

| Configuration | Result |
|---|---|
| SOC-Audit-Policy GPO | Configured |
| Standard audit subcategories | 11 configured |
| Success and Failure auditing | Enabled for all 11 |
| Audit Process Creation | Enabled (Success) |
| Command-line auditing | Enabled |
| Event ID 4688 | Successfully verified with command-line data |

**Total configured audit subcategories: 12**

## 10. Security Monitoring Relevance

The configured audit policies provide security visibility to support:

- Authentication and Kerberos monitoring.
- Windows brute-force detection.
- Active Directory account lifecycle monitoring.
- Security group modification monitoring.
- User logon and logoff tracking.
- Account lockout investigation.
- Audit policy modification monitoring.
- Process execution monitoring and command-line investigation.

These configurations establish the Windows auditing foundation for subsequent SIEM detection rules, alert triage, and SOC investigation workflows.