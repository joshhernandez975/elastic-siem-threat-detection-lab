# Technical Implementation

## 1. Environment Setup

- Windows 11 host
- Ubuntu through WSL2
- Docker Desktop
- Elasticsearch 8.19.26
- Kibana 8.19.26

Elasticsearch and Kibana were deployed as Docker containers on a dedicated Docker network.

Both services were exposed locally rather than publicly.

## 2. Log Collection

Linux sudo authentication events were collected using journalctl.

```bash
journalctl _COMM=sudo -o json --no-pager > linux-auth.json
```

The exported JSON logs were manually imported through Kibana.

Source index: `soc-linux-auth`

Original events collected: 22

## 3. Timestamp Normalization

The original dataset did not contain an Elasticsearch-compatible `@timestamp` date field.

The Linux journal timestamp was stored as a numeric value representing microseconds since the Unix epoch.

A separate destination index was created:

`soc-linux-auth-normalized`

A date mapping was assigned to `@timestamp`.

The following Painless script converted microseconds into milliseconds during reindexing:

```painless
ctx._source['@timestamp'] = Long.parseLong(ctx._source['__REALTIME_TIMESTAMP'].toString()) / 1000L;
```

All 22 original documents were successfully reindexed without failures.

## 4. Detection Engine Troubleshooting

The Elastic Security detection engine initially failed because Kibana lacked an encrypted saved objects encryption key.

The Kibana keystore was created using:

```powershell
docker exec -it kibana /usr/share/kibana/bin/kibana-keystore create
```

The required encryption setting was added using:

```powershell
docker exec -it kibana /usr/share/kibana/bin/kibana-keystore add xpack.encryptedSavedObjects.encryptionKey
```

A private encryption key was entered interactively.

Kibana was then restarted:

```powershell
docker restart kibana
```

The detection engine subsequently became accessible.

## 5. Detection Testing

A custom ingest pipeline was created to assign current timestamps to controlled synthetic events.

Simulated events were marked with:

```json
{
  "lab_simulated": true
}
```

Nine synthetic events were introduced:

- Four authentication failures for the negative control.
- Five authentication failures for the positive control.

The negative control generated no alert.

The positive control generated one medium-severity alert.

## 6. Data Validation

| Metric | Result |
|---|---:|
| Original journal events | 22 |
| Synthetic test events | 9 |
| Total indexed events | 31 |
| Authentication failures | 10 |
| Privileged sessions | 7 |
| Validated detection rules | 1 |

## 7. Security Considerations

- Credentials and encryption keys are excluded from this repository.
- Testing was limited to an authorized local environment.
- Synthetic events were distinguished from original journal records.
- No external systems were targeted.
- Continuous automated log ingestion was not implemented.

## 8. Future Improvements

- Automated log collection through Elastic Agent.
- Elastic Common Schema field normalization.
- Persistent Docker configuration and keystore storage.
- Windows authentication monitoring.
- Additional detection rules and investigation scenarios.
