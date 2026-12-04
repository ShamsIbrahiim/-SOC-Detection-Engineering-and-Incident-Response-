# Sysmon Deployment and Verification

## 1. Objective

Deploy Microsoft Sysmon on the Windows Domain Controller and Windows 10 Client to provide detailed system telemetry for security monitoring and SIEM detection engineering.

## 2. Environment

| Component | Details |
|---|---|
| Domain Controller | Windows Server 2022 |
| Domain Controller Hostname | PDC2022 |
| Windows Endpoint | Windows 10 Client |
| Sysmon Source | Microsoft Sysinternals |
| Configuration | SwiftOnSecurity sysmonconfig-export.xml |

## 3. Sysmon Configuration Source

Sysmon was deployed using the community configuration provided by SwiftOnSecurity.

Configuration repository:

https://github.com/SwiftOnSecurity/sysmon-config

![SwiftOnSecurity Sysmon Configuration](Images/Server/2.png)

The same configuration file was used for both Windows systems.

## 4. Domain Controller Deployment

Sysmon was installed on the Domain Controller (PDC2022) using an elevated Command Prompt.

**Installation command:**

```cmd
Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

### Installation Evidence

![Sysmon Installation Command](Images/Server/4.png)

![Sysmon Successful Installation](Images/Server/5.png)

The installation completed successfully, and the Sysmon driver and service were started.

### Event Verification

Sysmon events were verified through:

`Event Viewer > Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`

Event ID 1 (Process Create) was observed, confirming that Sysmon was generating process execution telemetry.

![Domain Controller Sysmon Events](Images/Server/6.png)

## 5. Windows 10 Client Deployment

Sysmon was also installed on the domain-joined Windows 10 Client using the same configuration file.

**Installation command:**

```cmd
Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

### Installation Evidence

![Windows 10 Client Sysmon Installation](Images/Client/3.png)

### Event Verification

Sysmon Operational logs were checked in Event Viewer, and generated events were observed on the Windows 10 Client.

![Windows 10 Client Sysmon Events](Images/Client/4.png)

## 6. Deployment Summary

| System | Deployment | Verification |
|---|---|---|
| Windows Server 2022 (PDC2022) | Successful | Sysmon Operational events observed |
| Windows 10 Client | Successful | Sysmon Operational events observed |

## 7. Security Monitoring Relevance

Sysmon provides detailed endpoint telemetry that supports:

- Process creation monitoring.
- Suspicious process execution investigation.
- Network connection monitoring.
- Security event correlation.
- Detection engineering and incident investigation.

The deployment extended endpoint visibility across both the Domain Controller and Windows 10 Client, providing additional telemetry for the Wazuh SIEM environment.