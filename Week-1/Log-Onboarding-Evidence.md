# Log Onboarding Evidence

This document provides evidence that Windows and Linux endpoints are successfully forwarding logs to the Wazuh SIEM platform.

## 1. Windows 10

- **Agent Name:** Windows-Client
- **Agent ID:** 002
- **IP Address:** 192.168.163.4
- **Log Source:** Windows Application Event Log
- **Event ID:** 302
- **Event Description:** The database engine has successfully completed recovery steps.
- **Event Channel:** Application

![Windows 10 Log Evidence](../Images/Windows10-Log-Evidence.png)

## 2. Windows Server 2022

- **Agent Name:** Windows-DC
- **Agent ID:** 001
- **IP Address:** 192.168.163.3
- **Log Source:** Windows Security Event Log
- **Event ID:** 4634
- **Event Description:** An account was successfully logged off.
- **Logon Type:** 3
- **Target Account:** PDC2022$

![Windows Server Log Evidence](../Images/WindowsServer-Log-Evidence.png)

## 3. Red Hat Enterprise Linux 9

- **Agent Name:** RHEL-Endpoint
- **Agent ID:** 003
- **IP Address:** 192.168.163.5
- **Log Source:** SSH / PAM Authentication Logs
- **Event Description:** Failed login attempt.
- **Source IP:** 192.168.163.131
- **Target User:** shams
- **Rule ID:** 5716
- **Rule Level:** 5

![RHEL Log Evidence](../Images/RHEL-Log-Evidence.png)

## Summary

The three endpoints are successfully forwarding logs to the centralized Wazuh SIEM platform. The collected events include Windows Application and Security events, as well as Linux SSH/PAM authentication failures.