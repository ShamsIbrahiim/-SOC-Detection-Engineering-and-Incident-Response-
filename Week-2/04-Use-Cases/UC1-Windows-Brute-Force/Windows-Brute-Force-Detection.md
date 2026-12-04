# Use Case 1: Windows Brute Force Detection

## 1. Objective
Detect repeated failed logon attempts against a Windows host, indicating a possible brute force attack.

## 2. Attack Simulation

| Field | Value |
|---|---|
| Tool | NetExec (SMB module) |
| Source | Kali Linux (`192.168.163.131`) |
| Target | HR-PC01 / Windows-Client (`192.168.163.4`) |
| Target Account | `socuser` |

**Command:**
```bash
netexec smb 192.168.163.4 -u socuser -p passwords.txt
```

**Attack Simulation Evidence:**

![NetExec Brute Force Simulation](Images/10.png)

## 3. Baseline Detection – Default Wazuh Rule

Wazuh's default rule detected each failed logon attempt individually.

| Field | Value |
|---|---|
| Rule ID | `60122` |
| Description | Logon Failure - Unknown user or bad password |
| Level | 5 |
| Event ID | `4625` |
| Default MITRE Mapping | `T1531` – Account Access Removal (Impact) |

**Baseline Detection Evidence:**

![Failed Logon Events](Images/event.png)

## 4. Custom Correlation Rule

The default MITRE mapping (`T1531`) does not accurately represent this scenario. A custom correlation rule was created to correlate repeated authentication failures from the same source IP and classify the activity as Brute Force (`T1110`).

**Configuration file:** `/var/ossec/etc/rules/local_rules.xml`

```xml
<group name="local,windows,authentication_failurs,">
  <rule id="100001" level="10" frequency="5" timeframe="120">
    <if_matched_sid>60122</if_matched_sid>
    <same_field>win.eventdata.ipAddress</same_field>
    <description>Multiple Windows login failures from same source IP - possible Brute Force attack</description>
    <mitre>
      <id>T1110</id>
    </mitre>
    <group>authentication_failurs,</group>
  </rule>
</group>
```

**Custom Rule Evidence:**

![Custom Brute Force Correlation Rule](Images/rule.png)

## 5. Final Detection Result

The custom correlation rule generated a higher-severity alert after repeated failed logon attempts from the same source IP.

| Field | Value |
|---|---|
| Rule ID | `100001` |
| Description | Multiple Windows login failures from same source IP - possible Brute Force attack |
| Level | 10 |
| MITRE Technique | `T1110` – Brute Force |
| MITRE Tactic | Credential Access |
| Source IP | `192.168.163.131` |
| Target Account | `socuser` |
| Target Host | `HR-PC01.test.local` |

**Final Correlation Alert:**

![Final Brute Force Correlation Alert](Images/event-after-colleration.png)

## 6. Status

**Completed** – The custom correlation rule successfully detects repeated Windows authentication failures and maps the activity to MITRE ATT&CK technique `T1110` (Brute Force).