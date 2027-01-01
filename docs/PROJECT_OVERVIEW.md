# Project overview

## Problem and motivation

Localized environmental measurements are valuable for exploring how heat, humidity, airborne particulate matter and light vary across places and time. The project asks how a low-cost, distributed sensing network can collect consistent, traceable measurements while operating under practical constraints such as power stability, network interruptions and sensor limitations.

## Objectives

1. Build and validate a first environmental-monitoring node before replicating it.
2. Collect temperature (°C), relative humidity (%RH), relative light readings and particulate mass concentration estimates (PM1.0, PM2.5, PM10).
3. Record measurement time, sensor quality and device identity with the telemetry.
4. Ingest and retain raw and derived measurements in a locally managed database.
5. Extend the design to three study locations in Chennai, separated by approximately 10 km or more where site access permits.
6. Build a historical dataset over approximately 6–9 months after reliable deployment.
7. Explore anomaly detection, visualization and notifications using verified historical measurements.

## Research and engineering questions

- How consistently can a low-cost sensor node collect and timestamp measurements?
- Can the backend distinguish invalid, duplicate and missing data from acceptable readings?
- How do measurements vary between nodes and across daily or seasonal periods?
- Can statistical or ML methods identify unusual readings without mistaking instrument faults for real environmental anomalies?

## Scope and boundaries

The first objective is a reliable prototype, not a commercial product. Node 1 has undergone individual and combined bench tests; the distributed field deployment, dashboard and ML work are not complete. The platform is not calibrated as a regulatory monitoring instrument and cannot establish that a location is safe or unsafe. No clinical, regulatory or causal conclusions are claimed.

## Intended outcome

An independently documented engineering prototype that integrates electronics, communication protocols, software infrastructure, data-quality checks and reproducible analysis. A successful early milestone is verified, continuous data ingestion from Node 1, followed by controlled replication and long-term recording.
