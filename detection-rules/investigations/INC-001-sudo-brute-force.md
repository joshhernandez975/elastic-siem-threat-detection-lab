# Incident Report: INC-001

## Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Date | December 15, 2026 |
| Detection | Linux - Potential Sudo Brute Force |
| Severity | Medium |
| Risk Score | 47 |
| Hostname | lab-test-positive |
| User ID | 2002 |
| Failed Authentication Events | 5 |
| Status | Closed |
| Classification | Benign True Positive - Authorized Simulation |

## Executive Summary

Elastic Security generated a medium-severity alert after detecting five failed sudo authentication events associated with the same hostname and user ID.

An investigation was conducted to determine the scope of the activity and whether successful privileged authentication followed the failed attempts.

## Investigation

### 1. Identify Related Events

KQL query:

```kql
_HOSTNAME: "lab-test-positive" AND _UID: 2002
```

Result: 5 related authentication failure events.

### 2. Investigate Successful Privileged Authentication

KQL query:

```kql
_HOSTNAME: "lab-test-positive" AND _UID: 2002 AND MESSAGE: "session opened"
```

Result: 0 matching events.

No evidence of successful privileged authentication was identified within the investigated data.

### 3. Assess Impact

- Five failed authentication events identified.
- No successful privileged session observed.
- Activity confirmed as an authorized lab simulation.
- No actual system compromise identified.

## Recommended Containment

If equivalent activity were confirmed as malicious in a production environment:

1. Restrict or temporarily disable the affected account.
2. Isolate the affected endpoint if compromise is suspected.
3. Review authentication and endpoint activity across related systems.
4. Reset compromised credentials where appropriate.
5. Escalate according to organizational incident response procedures.

No containment was necessary for this authorized simulation.

## Final Disposition

The alert was classified as a benign true positive because the detection correctly identified the simulated authentication failure pattern.

The alert was closed following validation.

## Lessons Learned

- Detection alerts require investigation before determining malicious intent.
- Failed authentication does not necessarily indicate compromise.
- Correlating events by hostname, user ID, and timestamp helps establish incident scope.
- Positive and negative control testing improves confidence in detection logic.

## Detection Evidence

![Elastic Security Detection Alert](../../sudo-brute-force-alert.webp.webp)
