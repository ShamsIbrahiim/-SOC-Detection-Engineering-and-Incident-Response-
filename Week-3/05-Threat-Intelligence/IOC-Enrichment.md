# IOC Enrichment – Source IP Analysis

## 1. Overview

This section documents the enrichment of an Indicator of Compromise (IOC), focusing on the source IP address `192.168.163.131` observed during the simulated security incidents.

## 2. IOC Information

| Field | Value |
|---|---|
| IP Address | `192.168.163.131` |
| Type | Private (RFC 1918) – Internal lab network |
| Public Reputation | N/A (private IP, not externally routable) |
| Context in Lab | Kali Linux attacker machine (simulated adversary) |
| Associated Activity | SMB/NTLM brute force (UC1), account creation follow-up logon (UC2) |

## 3. Public Threat Intelligence Limitation

The IP address `192.168.163.131` belongs to a private/internal lab network.

Therefore, public threat-intelligence platforms such as VirusTotal, AbuseIPDB, and Shodan return no public reputation data for this address.

This is expected behavior and is documented as a limitation of the lab environment.

## 4. Simulated Production Equivalent

In a real production environment, an external attacking IP would be queried against:

- **AbuseIPDB:** To retrieve the abuse confidence score.
- **VirusTotal:** To identify known malicious associations and reputation information.
- **Shodan:** To review exposed ports and services.

These sources can provide additional context, including known malicious campaigns and geolocation information.

## 5. Recommended Enrichment Workflow

When receiving an alert containing an external source IP, the SOC analyst follows this workflow:

1. Identify the external source IP from the security alert.
2. Query the IP using the AbuseIPDB API.
3. Cross-reference the result with VirusTotal.
4. Review exposed ports and services using Shodan.
5. Document the reputation score and enrichment findings in the triage report.
6. Use the collected information to support the blocking or escalation decision.

## 6. Conclusion

The lab enrichment exercise demonstrates how an analyst identifies an IOC and documents its context.

Although the private lab IP cannot be evaluated through public reputation services, the exercise establishes a workflow that can be applied to external IP addresses in a production SOC environment.