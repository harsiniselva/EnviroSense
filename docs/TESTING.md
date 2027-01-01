# Testing and evaluation

## Evidence status (1 January 2027)

This record summarizes reported project diagnostics and the December project review. It is not a new independent test run. The earlier review identified integration blockers; later bench results are recorded separately.

| Area | Observation | Evidence boundary |
|---|---|---|
| SHT30 | CRC checks passed in reported testing; an example reading was approximately 29.7 °C and 75.6% RH | Sensor communication and plausibility; not accuracy calibration |
| LM393 LDR | Analog response changed with light exposure | Relative response; not a lux calibration |
| PMS5003 | Valid 32-byte frames and checksum validation reported | Frame integrity; not PM accuracy or continuous availability |
| DS3231 | RTC detected; time advanced after setup; EEPROM tests reported separately in earlier review | Not a completed extended power-loss retention test |
| MicroSD | Component-level test files/read-write checks succeeded | Integrated logger acceptance pending; earlier empty-file issue documented |
| ESP-01 | Wi-Fi association and a later HTTP POST with 200 response reported | Successful response is not proof of uninterrupted end-to-end database capture |
| Node 1 | Approximately 60-minute stability run reported | Short-duration bench result only |
| Backend | Development API health and database connection checks passed | Development environment, not public production readiness |
| Decoder / ingestion | Valid/corrupt PMS checks and multiple invalid-payload rejection checks reported | Selected test cases; no complete coverage or security audit claim |

## Earlier issues and engineering responses

- Particulate sensor supply voltage drop was observed; later valid frames were obtained after changes. Re-test voltage under combined load.
- Integrated MicroSD files were empty in an earlier test despite successful isolated tests. Verify file growth and complete readback during combined operation.
- RTC initially indicated lost power; later time-setting diagnostics improved. Perform a main-power-off retention test.
- Earlier ESP-01 HTTP attempt did not establish successful telemetry. A later successful HTTP response was reported, but continuous data-path reconciliation remains outstanding.

## Proposed acceptance plan

| Test | Proposed acceptance evidence |
|---|---|
| Combined node bench test | Valid sensor readings, frame integrity, timestamp continuity, persistent local files |
| 24-hour supervised run | Log uptime/reset count, expected vs captured observations, timestamp gaps, stale/invalid frames and supply observations |
| API reconciliation | Compare expected submissions, accepted records, rejected batches, duplicates and stored rows |
| Network interruption | Demonstrate how records are buffered, replayed and deduplicated; report any loss |
| Power interruption | Verify restart, clock retention, file integrity and recovered collection |
| Multi-node comparison | Co-locate nodes temporarily and record inter-unit differences before field placement |
| Extended deployment | Report availability, drift, missingness and maintenance events over time |
| Future ML evaluation | Time-aware splits, baseline comparison, precision/recall where labeled events exist, and false alerts per interval |

Acceptance thresholds should be defined before long runs (including sampling cadence and expected record counts). No 24-hour or multi-site pass rate, model accuracy, calibration certificate or production uptime is claimed at present.
