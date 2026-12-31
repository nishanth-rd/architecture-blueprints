# Industrial Automated Driving (Closed Environment): Startup vs. Enterprise Software Architecture

> Pure software only (no robotics frameworks). Split into **Edge-Vehicle Device (Hot Path)** for real-time local driving inside a closed site and **Cloud (Cold Path)** for mission programming, periodic instruction updates, fleet monitoring, and model rollouts.

---

## 1. Edge-Vehicle Device (Hot Path — On-Vehicle / Milliseconds)

Executes downloaded missions locally so the vehicle drives safely even when Wi-Fi/cellular drops.

| # | Step | Startup Way | Enterprise Way | Why Upgrade |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Sense (Vehicle Data)** | `MQTT` / `WebSockets` + `Protobuf` | `ZeroMQ` / local `MQTT` (`EMQX`) + `Protobuf` | Sub-ms high-rate sensor ingestion |
| 2 | **Local Map & Instruction Store** | `SQLite` / JSON mission file | `SQLite` (WAL) + signed mission cache | Atomic updates + instant rollback |
| 3 | **Instruction Sync (Cloud → Edge)** | Periodic HTTP poll (`cron`) | `MQTT` / `gRPC` delta sync + checksum | Reliable offline-resume & bandwidth savings |
| 4 | **Localization & State** | In-memory dict + basic filters | `Redis` / local ring buffer + state fusion | Low-latency pose & obstacle tracking |
| 5 | **Mission Orchestrator** | Python state machine | Local `Temporal` / event-driven FSM | Crash-proof step execution & retries |
| 6 | **Route & Speed Rules** | Hardcoded Python checks | `OPA` (geofence/speed) + `OR-Tools` | Versioned zone rules + optimal local path |
| 7 | **Perception / ML Decision** | `LightGBM` / `ONNX` model | `TensorRT` / `ONNX Runtime` | Deterministic low-latency inference |
| 8 | **Pre-Action Safety Guard** | Bounds & obstacle checks | Independent safety monitor + bounds verifier | Hard stop override on bad commands |
| 9 | **Actuator Trigger** | Local socket / `CAN` wrapper | Deterministic `gRPC` / `CAN` + watchdog | Guaranteed ordered drive/brake commands |
| 10 | **Local Log & Health** | `structlog` + local file | Buffered telemetry queue + edge watchdog | Safe halt + sync logs when online |

---

## 2. Cloud Frameworks (Cold Path — Remote / Seconds–Minutes)

Where operators program what vehicles should do, validate updates, push them periodically, and monitor fleet health.

| # | Step | Startup Way | Enterprise Way | Why Upgrade |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Mission Programming** | Web form / JSON config in Git | Fleet UI / declarative DSL + GitOps | Auditable routes, schedules & rules |
| 2 | **Validation & Simulation** | Basic schema check (`Pydantic`) | `OPA` policy check + headless replay sim | Catch unsafe routes before vehicle upload |
| 3 | **Version & Package** | Versioned files in `S3` | Signed artifact registry + schema versioning | Tamper-proof, traceable instruction bundles |
| 4 | **Periodic Update Dispatch** | Scheduled push / poll endpoint | `MQTT` / `IoT` fleet rollout (canary → all) | Staged updates across vehicles safely |
| 5 | **Ingest (Vehicle → Cloud)** | `FastAPI` webhook / `MQTT` bridge | `MQTT` Bridge → `Apache Kafka` + `Protobuf` | Durable replay, fan-out & backpressure |
| 6 | **Fleet Storage & History** | `PostgreSQL` | `Iceberg` / `Delta Lake` + `TimescaleDB` | Cheap long-term trips, faults & audits |
| 7 | **Retraining & Model Rollout** | Manual scripts + file copy | `MLflow` + staged OTA (canary → fleet) | Safe model upgrades with fast rollback |
| 8 | **Observability & Alerts** | `Sentry` + basic logs | `OpenTelemetry` + `Grafana` + `Prometheus` | Real-time fleet status, geofence & fault alerts |

**Runtime base (Enterprise):** `Kubernetes` in the cloud; containerized edge runtime (`Docker` / `k3s`) on each vehicle.
