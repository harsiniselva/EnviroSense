# EnviroSense
### Distributed IoT Environmental Monitoring and Analytics

**Development status:** Active prototype | **Target:** initial integrated system by 31 January 2027 | **Last status update:** 1 January 2027

EnviroSense (currently developed as Smart Environment Monitor) is an engineering project to monitor local environmental conditions across multiple locations in Chennai. It combines embedded sensing, Wi-Fi telemetry, local data storage, a containerized ingestion backend and a planned analytics pipeline. The goal is to create a reliable, long-term dataset before experimenting with anomaly detection and environmental notifications.

## Why this project?

Environmental conditions can vary considerably between neighborhoods and over time. A single measurement cannot describe those variations. This project explores whether a small network of affordable sensor nodes can capture useful local patterns, while accounting for sensor reliability, missing data, power interruptions and differences in measurement conditions.

The system is designed as an educational and exploratory monitoring platform, not a certified air-quality or public-health warning service.

## System at a glance

| Layer | Approach |
|---|---|
| Edge hardware | Arduino Nano + ESP-01 for Node 1; ESP8266 NodeMCU planned for Nodes 2–3 |
| Sensing | SHT30 temperature/relative humidity, LM393 LDR relative light, PMS5003 particulate matter |
| Local time and storage | DS3231 RTC, MicroSD |
| Connectivity | Wi-Fi and HTTP telemetry, device identification and authenticated ingestion |
| Backend | Python, Flask, PostgreSQL, Docker Compose |
| Future analytics | Python, NumPy, pandas, scikit-learn, statsmodels; anomaly detection after sufficient data collection |
| Deployment | Three geographically separated nodes planned; local-first storage |

```mermaid
flowchart LR
    subgraph Edge["Edge monitoring"]
        N1["Node 1: Arduino Nano + ESP-01<br/>Prototype tested"]
        N2["Node 2: NodeMCU<br/>Planned"]
        N3["Node 3: NodeMCU<br/>Planned"]
    end
    N1 -->|Wi-Fi / HTTP telemetry| API["Flask ingestion API<br/>Development foundation"]
    N2 -.->|Planned| API
    N3 -.->|Planned| API
    API --> DB[("PostgreSQL<br/>Local data store")]
    DB -.-> ANA["Time-series analysis<br/>Planned"]
    ANA -.-> DASH["Dashboard and alerts<br/>Planned"]
```

## Progress snapshot

| Milestone | Status |
|---|---|
| Node 1 sensor bring-up: temperature, humidity, light, particulate matter | Bench tested |
| RTC and MicroSD component tests | Bench tested; full integrated logging acceptance pending |
| Node 1 Wi-Fi/HTTP connectivity | Successful HTTP response reported in later bench testing |
| Node 1 short-duration stability | Approximately 60-minute bench run reported |
| Flask / PostgreSQL development infrastructure | Development foundation tested |
| Ingestion validation and device authentication | Development checks reported |
| Sustained end-to-end capture, reconciliation and recovery | In progress / not yet accepted |
| Nodes 2–3, multi-site monitoring | Planned |
| Dashboard, historical analysis, machine learning and alerts | Planned |

Short bench tests are not equivalent to verified uninterrupted 24/7 collection. The January target is for initial integration and validation, not the completion of the intended 6–9 month dataset or validated ML results.

## Engineering emphasis

- Validate sensor frames and quality indicators rather than treating every raw value as trustworthy.
- Preserve original measurements and timestamps for future analysis.
- Separate development from deployment environments.
- Design for connectivity interruptions and device restarts; prove that recovery works through testing.
- Protect credentials and private deployment information.
- Evaluate analytical models only after enough reliable, representative data is available.

## Documentation

| Topic | Documentation |
|---|---|
| Project goals and scope | [Project overview](docs/PROJECT_OVERVIEW.md) |
| Design, components and data flow | [System architecture](docs/SYSTEM_ARCHITECTURE.md) |
| Hardware and communication protocols | [Hardware design](docs/HARDWARE.md) |
| Software, hardware and analytical tools | [Technical stack](docs/TECH_STACK.md) |
| Data architecture and validation | [Data engineering](docs/DATA_ARCHITECTURE.md) |
| Bench tests and evidence boundaries | [Testing and evaluation](docs/TESTING.md) |
| Project development status | [Development status](docs/DEVELOPMENT_STATUS.md) |
| Proposed analytics and validation | [ML and analytics plan](docs/ML_ANALYTICS_PLAN.md) |
| Risks and limitations | [Limitations](docs/LIMITATIONS.md) |
| Privacy and responsible use | [Privacy and ethics](docs/PRIVACY_AND_ETHICS.md) |
| January milestones and long-term goals | [Roadmap](docs/ROADMAP.md) |
| Engineering decisions and learning | [Development journey](docs/DEVELOPMENT_JOURNEY.md) |
| Project changes | [Changelog](CHANGELOG.md) |
| Public/private repository boundary | [Repository scope](REPOSITORY_SCOPE.md) |

## About this repository

This is a public technical showcase, intended to communicate the project's architecture, engineering approach and development progress. Implementation code, configuration secrets, network details, exact sensor locations and unreviewed logs are maintained privately. This repository is not a deployable release.
