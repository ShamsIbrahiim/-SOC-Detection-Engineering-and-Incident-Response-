# SOC Operational Dashboard

## 1. Objective

A centralized operational dashboard was built in Wazuh (OpenSearch Dashboards) to provide SOC analysts with immediate situational awareness across all monitored assets.

It helps monitor security alerts, identify suspicious activity, understand attack patterns, and observe the distribution of security events across the environment.

## 2. Dashboard Configuration

| Field | Value |
|---|---|
| Platform | Wazuh (OpenSearch Dashboards) |
| Index Pattern | `wazuh-alerts-*` |
| Dashboard Type | SOC Operational Dashboard |
| Number of Panels | 5 |

## 3. Dashboard Overview

The dashboard consists of five visualization panels:

### 3.1 Alert Volume Over Time

Tracks the overall rate of security alerts over time, helping identify unusual spikes in activity.

**Evidence:**

![Alert Volume Over Time](Images/Widget%201%20Alert%20Volume%20Over%20Time/1.png)

### 3.2 Top Attackers (Source IP)

Ranks source IP addresses by alert count, helping identify the most active attacking hosts in the monitored environment.

### 3.3 Top Targeted Hosts

Ranks monitored agents by alert count, identifying which systems are most frequently targeted.

### 3.4 Alerts by Severity Level

Breaks down security alerts by Wazuh rule level, highlighting the proportion of high-severity events.

### 3.5 MITRE Techniques Detected

Summarizes detected activity by MITRE ATT&CK technique, providing an overview of adversary behavior patterns observed in the environment.

## 4. Dashboard Screenshots

The following screenshots demonstrate the final SOC Operational Dashboard configuration and its visualizations.

![Dashboard Screenshot 1](Images/Final%20Dashboard/1.png)

![Dashboard Screenshot 2](Images/Final%20Dashboard/2.png)

![Dashboard Screenshot 3](Images/Final%20Dashboard/3.png)

![Dashboard Screenshot 4](Images/Final%20Dashboard/4.png)

## 5. Widget Evidence

Each dashboard panel is supported by its corresponding configuration and visualization screenshots.

### Widget 1 – Alert Volume Over Time

![Widget 1 Evidence 1](Images/Widget%201%20Alert%20Volume%20Over%20Time/1.png)

![Widget 1 Evidence 2](Images/Widget%201%20Alert%20Volume%20Over%20Time/2.png)

![Widget 1 Evidence 3](Images/Widget%201%20Alert%20Volume%20Over%20Time/3.png)

![Widget 1 Evidence 4](Images/Widget%201%20Alert%20Volume%20Over%20Time/4.png)

### Widget 2 – Top Attackers (Source IP)

![Widget 2 Evidence 1](Images/Widget%202%20Top%20Attackers/1.png)

![Widget 2 Evidence 2](Images/Widget%202%20Top%20Attackers/2.png)

![Widget 2 Evidence 3](Images/Widget%202%20Top%20Attackers/3.png)

![Widget 2 Evidence 4](Images/Widget%202%20Top%20Attackers/4.png)

### Widget 3 – Top Targeted Hosts

![Widget 3 Evidence 1](Images/Widget%203%20Top%20Targeted%20Hosts/1.png)

![Widget 3 Evidence 2](Images/Widget%203%20Top%20Targeted%20Hosts/2.png)

![Widget 3 Evidence 3](Images/Widget%203%20Top%20Targeted%20Hosts/3.png)

![Widget 3 Evidence 4](Images/Widget%203%20Top%20Targeted%20Hosts/4.png)

### Widget 4 – Alerts by Severity Level

![Widget 4 Evidence 1](Images/Widget%204%20Alerts%20by%20Severity%20Level/1.png)

![Widget 4 Evidence 2](Images/Widget%204%20Alerts%20by%20Severity%20Level/2.png)

![Widget 4 Evidence 3](Images/Widget%204%20Alerts%20by%20Severity%20Level/3.png)

![Widget 4 Evidence 4](Images/Widget%204%20Alerts%20by%20Severity%20Level/4.png)

### Widget 5 – MITRE Techniques Detected

![Widget 5 Evidence 1](Images/Widget%205%20MITRE%20Techniques%20Detected/1.png)

![Widget 5 Evidence 2](Images/Widget%205%20MITRE%20Techniques%20Detected/2.png)

![Widget 5 Evidence 3](Images/Widget%205%20MITRE%20Techniques%20Detected/3.png)

![Widget 5 Evidence 4](Images/Widget%205%20MITRE%20Techniques%20Detected/4.png)

## 6. Result

The SOC Operational Dashboard provides a centralized view of security monitoring activities through five visualization panels.

It supports alert monitoring, identification of active source IPs, tracking targeted hosts, severity analysis, and MITRE ATT&CK technique visibility.