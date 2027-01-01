# Development journey

The project developed from an environmental-monitoring idea into a modular sensing and data infrastructure prototype. The design has been refined through practical testing rather than treating hardware assembly and software configuration as automatic indicators of success.

## Lessons from the engineering process

1. **Start with individual modules.** The Arduino and ESP-01 communication path and the sensors were tested independently before combined operation.
2. **Treat physical constraints as part of computing.** The particulate sensor power-drop issue and mixed logic levels motivated more careful power and interface testing.
3. **Verify persistence, not just initialization.** MicroSD initialization passed in earlier testing, but empty integrated files exposed the need for actual write/readback evidence.
4. **Build a data foundation early.** The local Flask/PostgreSQL service and ingestion-validation work create a structure for preserving meaningful environmental and operational metadata.
5. **Separate a successful request from sustained reliability.** A successful HTTP response and a short stability run are useful milestones, but the complete pipeline still needs confirmed continuous capture and recovery.
6. **Build trustworthy data before ML.** The anomaly-detection work depends on verified historical data, careful baselines and evaluation rather than a premature model accuracy claim.

## Current emphasis

Complete the first node, confirm recorded data end to end, then replicate the design. Record future test evidence and maintain transparent distinction between design intent and verified outcomes.
