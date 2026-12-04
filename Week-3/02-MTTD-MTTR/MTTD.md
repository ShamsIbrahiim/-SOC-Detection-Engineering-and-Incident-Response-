# MTTD (Mean Time To Detect)

## 1. Definition

MTTD is the average time between the occurrence of a malicious action and the moment Wazuh generates a corresponding alert.

## 2. MTTD Measurements

| Use Case | Attack Time | Alert Time | MTTD |
|---|---|---|---|
| UC1 – Brute Force (100001) | First failed attempt: 08:36:32 | Alert fired: 08:36:34 | ~2 seconds (per-event); correlation window: up to 120s for the aggregated alert |
| UC2 – Account Creation + Logon (100002) | Logon event: 01:41:16 | Alert fired: 01:41:19 | ~3 seconds |
| UC5 – Log Cleared (63103) | Command executed: ~09:11:09 | Alert fired: 09:11:12 | ~3 seconds |

## 3. Lab MTTD Result

The average MTTD of the above cases is approximately 3 seconds for base-rule detections.

For correlation rules, detection may take up to 600 seconds (10 minutes), depending on the configured timeframe. This represents the worst-case scenario, where the correlation rule waits for the full window if the second event occurs late.