# System architecture

## Design principles

A local-first, modular architecture supports multiple sensing nodes while keeping raw measurements separate from future analytical results. Device communication and backend validation are decoupled from visualization and modeling. A node must be validated in isolation and in the complete pipeline before being considered accepted.

## Node-level functional architecture

```mermaid
flowchart TB
    subgraph E["Node 1 edge device"]
        SHT["SHT30: temperature + humidity"]
        LDR["LM393 LDR: relative light"]
        PMS["PMS5003: particle measurements"]
        RTC["DS3231: timestamp"]
        MCU["Arduino Nano: acquisition and validation"]
        SD["MicroSD: local logging / recovery design"]
        WIFI["ESP-01: Wi-Fi transport"]
        PWR["Regulated power and backup-power design"]
        SHT -->|I2C| MCU
        RTC -->|I2C| MCU
        LDR -->|Analog / digital| MCU
        PMS -->|UART| MCU
        MCU -->|SPI| SD
        MCU -->|UART| WIFI
        PWR --> MCU
        PWR --> WIFI
    end
    WIFI -->|HTTP telemetry| SERVER["Local ingestion service"]
```

The MicroSD component has been tested. Reliable integrated file appending and offline replay still require acceptance tests. The backup-power design also requires complete switchover and runtime validation.

## Backend architecture

```mermaid
flowchart LR
    DEVICE["Device telemetry"] --> AUTH["Device authentication"]
    AUTH --> CHECK["Payload and schema validation"]
    CHECK --> DB[("PostgreSQL<br/>readings + frames + events")]
    CHECK --> RESP["Response / rejection"]
    DB -.-> QC["Future quality review + aggregation"]
    QC -.-> ANALYSIS["Future analytics / ML"]
    ANALYSIS -.-> VIS["Future visualization / notifications"]
```

### Design responsibilities

| Component | Responsibility | Current status |
|---|---|---|
| Edge controller | Acquire, parse, timestamp and package measurements | Bench-tested Node 1 components; integration acceptance pending |
| Network module | Transmit payloads over Wi-Fi | Node 1 HTTP response reported; full continuous path pending |
| Local storage | Retain records during typical operation and interruptions | Component testing reported; recovery design pending |
| Ingestion API | Identify/authenticate devices and validate submissions | Development foundation and validation checks reported |
| PostgreSQL | Preserve readings, particulate frames and device/ingestion events | Development connectivity and schema foundation established |
| Analytics | Quality filtering, aggregation and anomaly detection | Planned |
| Visualization | Explore trends across nodes and periods | Planned |

## Physical layout

The Node 1 design separates the power assembly, main controller/data-logging assembly and exposed environmental sensing into three functional compartments. The separation is intended to improve serviceability, placement and noise/heat management. Final mechanical, electrical and field acceptance remains pending. This is a conceptual diagram, not a construction drawing.

```mermaid
flowchart LR
    A["Power compartment<br/>Regulation and backup design"] --> B["Main electronics<br/>Controller, RTC, local storage and communications"]
    B --> C["Sensor compartment<br/>Environmental sensing and airflow"]
```

## Development vs. deployment

Development and intended production configurations are separated. Development API and database connectivity have been reported as working. Deployment hardening, transport protection, access policies, recovery from backups and sustained node-to-database performance are acceptance tasks, not completed production guarantees.
