# Hardware design

## Node configurations

| Module | Function | Node 1 | Nodes 2–3 |
|---|---|---|---|
| Arduino Nano (ATmega328P) | Acquisition and device-side control | Prototype | Not planned |
| ESP-01 (ESP8266) | Wi-Fi interface | Prototype | Integrated Wi-Fi on NodeMCU instead |
| NodeMCU ESP8266 | Combined controller/Wi-Fi | Not used for Node 1 | Planned |
| SHT30 | Digital temperature and RH | Tested | Planned |
| LM393 LDR module | Relative light sensing | Tested | Planned |
| PMS5003 | Optical particulate measurements | Valid frames observed | Planned |
| DS3231 RTC | Battery-backed timestamping | Detected and evaluated | Planned |
| MicroSD | Local logging | Component-level read/write tests | Planned |
| Power regulation and status indication | Reliable rails and diagnostics | Design / integration | Planned |

## Communication interfaces

- **I²C:** SHT30 and DS3231; level translation used in mixed-voltage Node 1 design.
- **UART:** PMS5003 frame reception and Arduino-to-ESP-01 communications.
- **SPI:** MicroSD interface.
- **Analog / digital I/O:** Light sensor output and status monitoring.
- **Wi-Fi / HTTP:** Forward device telemetry to the ingestion service.

The LM393 module's analog voltage is a relative light indicator. It is not treated as a calibrated lux measurement. The PMS5003 provides sensor-derived PM estimates, not reference-grade values.

## Design considerations

The prototype has a constrained microcontroller memory budget, mixed logic levels, separate regulated supply requirements and sensor modules with different communication characteristics. The design therefore prioritizes predictable serial framing, stable power, structured error reporting, suitable logic-level interfacing and modular testing.

Past integration work identified voltage drop at the particulate sensor and inconsistencies in integrated SD logging. Later valid frames and component tests are encouraging, but do not eliminate the need to verify supply margin and continuous writes under realistic combined load.

## Field acceptance checklist

- Confirm component compatibility, power integrity and local environmental exposure protection.
- Confirm valid timestamps, meaningful readings, frame checksums and non-empty persistent files.
- Verify uninterrupted operation, test restart/reconnection behavior and reconcile stored records.
- Compare duplicate nodes under similar conditions before separating them geographically.
- Protect exact placement details and exclude them from public photographs or logs.

This document describes architecture and reported tests, not wiring or electrical safety certification.
