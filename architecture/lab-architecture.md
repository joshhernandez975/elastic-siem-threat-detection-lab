# SOC Lab Architecture

## Infrastructure

| Component | Technology |
|---|---|
| Host Operating System | Windows 11 |
| Linux Environment | Ubuntu (WSL2) |
| Container Platform | Docker Desktop |
| Search and Storage | Elasticsearch 8.19 |
| SIEM and Visualization | Kibana / Elastic Security |
| Log Source | Linux systemd Journal |
| Detection Language | KQL |
| Data Transformation | Painless |

## Architecture Diagram

```mermaid
flowchart TD
    A[Windows 11 Host] --> B[Ubuntu WSL2]
    A --> C[Docker Desktop]
    B --> D[Linux Authentication Logs]
    D --> E[JSON Log Export]
    E --> F[Manual Log Import]
    C --> G[Elasticsearch]
    C --> H[Kibana]
    F --> G
    G --> I[Raw Authentication Index]
    I --> J[Normalized Authentication Index]
    K[Simulated Test Events] --> J
    J --> L[Elastic Security Detection Engine]
    J --> M[SOC Monitoring Dashboard]
    L --> N[Security Alerts]
    N --> O[Analyst Investigation and Triage]
    O --> P[Incident Report and Classification]
    H --> L
    H --> M
```

## Data Processing Workflow

1. Collect Linux authentication logs using journalctl.
2. Export authentication events in JSON format.
3. Import the logs into Elasticsearch through Kibana.
4. Normalize timestamps using a Painless reindexing script.
5. Execute a custom threshold-based detection rule.
6. Validate detection behavior using controlled test events.
7. Investigate generated alerts and document findings.
8. Visualize authentication activity through a SOC dashboard.

## Lab Scope and Limitations

This environment is a controlled, self-hosted cybersecurity lab. Logs were imported manually rather than through continuous endpoint monitoring. Simulated events were used to validate detection behavior without targeting external systems.
