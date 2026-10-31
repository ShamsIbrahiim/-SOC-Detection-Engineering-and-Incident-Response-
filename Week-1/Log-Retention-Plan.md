# Log Retention Plan

## 1. Overview

This document defines the proposed log retention strategy for the Wazuh SIEM lab environment. The objective is to retain security events for monitoring, investigation, troubleshooting, and future analysis.

## 2. Log Retention Requirements

| Log Category | Data Sources | Proposed Retention Period | Purpose |
|---|---|---|---|
| Windows Event Logs | Windows 10, Windows Server 2022 | 30 days | Monitor endpoint activity and investigate Windows events. |
| Linux Authentication Logs | Red Hat Enterprise Linux 9 | 30 days | Investigate SSH authentication attempts and suspicious access. |
| Wazuh Security Alerts | All onboarded agents | 90 days | Support security investigations, alert analysis, and incident review. |

## 3. Retention Strategy

- Collect logs centrally through Wazuh agents.
- Store and index collected events using the Wazuh platform.
- Retain security alerts for a longer period than general event logs.
- Monitor available disk space to prevent storage exhaustion.
- Review retention requirements periodically.

## 4. Storage Considerations

The retention period depends on available disk capacity, event volume, and system resources.

For this lab environment, the proposed retention periods are designed for a small-scale virtualized SIEM deployment.

## 5. Implementation Status

The retention periods listed in this document are proposed settings for the lab environment. Actual index lifecycle and deletion policies have not yet been configured or verified.

## 6. Summary

A defined retention strategy helps maintain the availability of collected logs and security alerts for investigation and future SOC analysis.