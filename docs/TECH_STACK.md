# Technical stack

| Category | Technologies | Role / status |
|---|---|---|
| Embedded platform | Arduino Nano (ATmega328P), ESP-01 (ESP8266) | Node 1 prototype |
| Planned edge platform | ESP8266 NodeMCU | Nodes 2 and 3 |
| Sensors | SHT30, LM393 LDR, PMS5003 | Node 1 bench-tested inputs |
| RTC and storage | DS3231, MicroSD | Component tests; integrated acceptance pending |
| Firmware | Arduino C/C++, Arduino IDE; ESP AT commands | Device control and communications |
| Interfaces | I²C, UART, SPI, ADC/digital I/O | Sensor and storage integration |
| Network | Wi-Fi, HTTP, structured JSON telemetry | Device-to-backend design; connectivity tested |
| Backend | Python, Flask | Development ingestion service |
| Persistence | PostgreSQL, psycopg, SQL | Development schema and data access |
| Infrastructure | Docker, Docker Compose, WSL2 | Local development environment |
| Data processing | NumPy, pandas | Available in backend environment; intended for later analysis |
| Statistical / ML analysis | scikit-learn, statsmodels | Available in environment; model work planned |
| Notifications and visualization | Dashboard/map and alert channels | Future, specific stack subject to selection |

Technologies listed as available or planned are not evidence of completed features. Versions, dependency lock files and deployment details are maintained privately.

## Core skills demonstrated or being developed

Embedded systems integration, sensor data acquisition, mixed communication protocols, HTTP telemetry, API/data modeling, relational database design, containerized development, software validation, failure-oriented testing, environmental-data quality and experimental planning.
