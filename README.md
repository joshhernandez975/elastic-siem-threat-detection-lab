
# Elastic SIEM | Threat Detection & Incident Response Lab

## Project Overview

Designed and deployed a self-hosted cybersecurity monitoring environment to develop practical experience in security operations, log analysis, detection engineering, and incident response.

The project demonstrates the complete lifecycle of an authentication-based security detection, from data ingestion and normalization to alert generation, investigation, validation, and closure.

## Project Documentation

| Documentation | Description |
|---|---|
| [Lab Architecture](architecture/lab-architecture.md) | Infrastructure and security data flow |
| [Technical Implementation](setup/technical-implementation.md) | Deployment, log collection, normalization, and troubleshooting |
| [Detection Engineering](detection-rules/linux-sudo-brute-force.md) | Custom detection logic, MITRE ATT&CK mapping, and validation |
| [SOC Investigation Report](investigations/INC-001-sudo-brute-force.md) | Alert triage, investigation, classification, and response recommendations |


**Author:** Joshua Hernandez  
**Certification:** CompTIA Security+  
**Project completed:** December 2026

## Technologies Used

- Elasticsearch
- Kibana / Elastic Security
- Docker Desktop
- Ubuntu / WSL2
- Windows PowerShell
- Linux Bash
- Kibana Query Language (KQL)
- Painless scripting
- Elasticsearch REST API
- MITRE ATT&CK Framework

## Lab Architecture

Windows 11 Host
- Docker Desktop
  - Elasticsearch
  - Kibana
- Ubuntu WSL2
  - Linux system logs
  - Authentication logs
  - Security investigations

Elasticsearch and Kibana communicate through a dedicated Docker network, with published service ports restricted to localhost.

## Project Objectives

- Deploy and securely configure a functional SIEM.
- Establish a Linux system and security baseline.
- Collect and normalize authentication logs.
- Investigate and correlate security events.
- Develop automated threat detection logic.
- Validate detection rules using controlled test data.
- Document incident investigation findings.
- Build a security monitoring dashboard.

## Detection Engineering

Developed a custom threshold-based detection rule to identify potential sudo brute-force activity.

| Parameter | Configuration |
|---|---|
| Rule Name | Linux - Potential Sudo Brute Force |
| Rule Type | Threshold |
| Threshold | 5 failed authentication events |
| Detection Window | 5 minutes |
| Execution Interval | 1 minute |
| Grouping | Hostname and User ID |
| Severity | Medium |
| Risk Score | 47 |
| MITRE Tactic | Credential Access |
| MITRE Technique | T1110 - Brute Force |
| MITRE Sub-technique | T1110.001 - Password Guessing |

## Detection Validation

Controlled synthetic events were introduced into Elasticsearch to validate the detection logic.

| Test Scenario | Expected Result | Actual Result |
|---|---|---|
| Four failed attempts | No alert | Pass |
| Five failed attempts | Alert generated | Pass |

The detection successfully generated an alert for the positive test case while excluding the negative test case.

## Security Investigation

Investigated the generated alert using Kibana and KQL.

- Identified the affected simulated hostname and user ID.
- Confirmed five matching authentication failures.
- Investigated potential subsequent privileged authentication.
- Identified no matching successful privileged sessions.
- Classified the activity as an authorized simulation.
- Closed the alert following investigation.

Final disposition: Benign True Positive.

## Security Monitoring Dashboard

Created a custom six-panel dashboard displaying:

- Total security events
- Privileged sessions
- Authentication failures
- Simulated events
- Security activity over time
- Authentication failures by hostname
  
 ![SOC Monitoring Dashboard](SOC-Dashboard.webp)

### Final Lab Metrics

| Metric | Result |
|---|---:|
| Original security logs | 22 |
| Synthetic test events | 9 |
| Total indexed events | 31 |
| Authentication failures | 10 |
| Privileged sessions | 7 |
| Validated detection rules | 1 |

## Challenges and Solutions

### Timestamp Normalization

Converted Linux journal timestamps from microseconds to milliseconds using Painless scripting and reindexed the documents with a properly mapped date field.

### Detection Engine Configuration

Troubleshot missing encrypted saved object configuration and resolved the issue using the Kibana keystore.

### Detection Validation

Created an ingest pipeline to timestamp and label synthetic events, enabling controlled positive and negative detection tests.

## Skills Demonstrated

- SIEM deployment and administration
- Containerized infrastructure
- Linux security investigations
- Security log ingestion and normalization
- Event correlation
- Detection engineering
- Alert triage and incident response
- MITRE ATT&CK classification
- Security visualization
- Technical troubleshooting

## Scope and Limitations

This project is a controlled personal home lab built for educational and portfolio purposes.

Authentication logs were manually imported, and detection testing was conducted using labeled synthetic events. Continuous automated endpoint log collection has not yet been implemented.

No unauthorized systems were targeted.

## Future Improvements

- Automated endpoint log collection
- Elastic Common Schema normalization
- Windows security event monitoring
- Additional detection rules and test scenarios
- Expanded incident response automation
