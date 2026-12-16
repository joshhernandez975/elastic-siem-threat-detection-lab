# Linux - Potential Sudo Brute Force

## Objective
Detect repeated failed sudo authentication attempts that may indicate password guessing or attempted privilege escalation.

## Rule Configuration

| Setting | Value |
|---|---|
| SIEM | Elastic Security |
| Rule Type | Threshold |
| Source Index | soc-linux-auth-normalized |
| Threshold | 5 or more events |
| Group By | _HOSTNAME, _UID |
| Execution Interval | 1 minute |
| Additional Lookback | 4 minutes |
| Severity | Medium |
| Risk Score | 47 |

## Detection Query

```kql
MESSAGE: "authentication failure" AND SYSLOG_IDENTIFIER: "sudo"
```

## MITRE ATT&CK Mapping

- Tactic: Credential Access (TA0006)
- Technique: Brute Force (T1110)
- Sub-technique: Password Guessing (T1110.001)

## Detection Validation

| Test | Failed Attempts | Expected Alerts | Actual Alerts |
|---|---:|---:|---:|
| Negative Control | 4 | 0 | 0 |
| Positive Control | 5 | 1 | 1 |

Both controlled tests produced the expected results.

## Potential False Positives

- Users repeatedly entering incorrect passwords.
- Authorized administrative testing.
- Misconfigured automation.

## Investigation Recommendations

1. Identify the affected hostname and user ID.
2. Review related authentication events.
3. Determine whether privileged access was successful.
4. Investigate subsequent suspicious activity.
5. Classify the alert and recommend containment if warranted.

## Limitations

Testing was conducted using simulated events in a controlled lab. The detection identifies suspicious authentication patterns but does not independently establish malicious intent.
