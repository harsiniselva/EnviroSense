# Data architecture and quality

## Data model

The development database separates device identities, sensor readings, particulate frames, device status and ingestion events. This supports independent analysis of measurements and operational problems.

| Logical entity | Purpose |
|---|---|
| devices | Associate observations and events with a registered node identity |
| sensor_readings | Temperature, humidity, relative light, RTC information, firmware metadata and quality indicators |
| pms5003_frames | Sensor-reported PM fractions, particle-count bins, frame validation and related metadata |
| device_status_events | Record operational warnings, faults and changes in node state |
| ingestion_events | Track submitted batches and validation or ingestion outcomes |

```mermaid
flowchart TB
    D["Registered device"]
    D --> R["Sensor readings"]
    D --> P["Particulate frames"]
    D --> S["Device status events"]
    D --> I["Ingestion events"]
    R -.-> Q["Future quality-controlled analysis"]
    P -.-> Q
    S -.-> Q
    I -.-> Q
```

## Quality and validation

- Preserve sensor values and available quality metadata instead of silently discarding context.
- Distinguish measurement time from submission time and document time-zone conventions before cross-node analysis.
- Check device registration, payload fields, ranges, lengths and particulate frame integrity.
- Treat repeated sequence values as a duplicate/validation condition rather than independent new observations.
- Set batch and payload limits to constrain development ingestion.
- Use authenticated device requests in development; keep credential material private.
- Plan to record missing, stale and invalid data explicitly rather than inventing replacements.

Development checks reported rejection of duplicate sequence submissions, invalid node identities, invalid submission timestamps, out-of-range LDR ADC values, invalid SHT30 raw-data length and invalid event severity. These results are validation tests, not proof of full production security or recovery.

## Retention and access

The intended long-term archive is approximately 6–9 months of observations once deployment becomes reliable. A local PostgreSQL database is the primary data store; optional external telemetry services are not essential to the architecture. Raw and derived data should be retained separately with documented transformations. A backup-and-restore test, storage sizing and retention policy remain necessary before long-term operation.

No real dataset or credentials are published with this showcase.
