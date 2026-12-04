# MTTR (Mean Time To Respond)

## 1. Definition

MTTR is the average time between alert generation and the completion of the analyst's response or remediation action.

## 2. Lab Limitation

This is a training environment with simulated attacks and no live incident response team. Therefore, MTTR was not measured empirically.

Instead, target MTTR values are defined based on industry best practice for a SOC of this maturity level.

## 3. Target MTTR

| Severity | Target MTTR |
|---|---|
| Critical (Level 12) | ≤ 15 minutes |
| High (Level 10) | ≤ 30 minutes |
| Medium (Level 5–8) | ≤ 2 hours |

## 4. Production SOC Measurement

In a production SOC, MTTR would be tracked from the `rule.id` alert timestamp to the ticket closure timestamp in the case management system (e.g., TheHive or Jira).