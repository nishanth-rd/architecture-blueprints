# Box Pick-and-Place: Startup vs. Enterprise Software Architecture

> Pure software only (no robotics frameworks). Split into **Edge (Hot Path)** for real-time in-place action and **Cloud (Cold Path)** for lightweight health monitoring, fleet analytics, and model updates.

---

## 1. Edge Frameworks (Hot Path — Local / Milliseconds)

Runs on-site so pick-and-place stays fast, safe, and keeps working even if the internet drops.

| # | Step | Startup Way | Enterprise Way | Why Upgrade |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Sense** | `MQTT` / `WebSockets` + `Protobuf` | `EMQX` / `HiveMQ` (`MQTT`) + `Protobuf` | Higher device capacity, QoS & reliability |
| 2 | **Local State / Memory** | `SQLite` / in-memory dict | `Redis` / `SQLite` (WAL) + local ring buffer | Faster lookups + survives restarts |
| 3 | **Orchestrator** | Python state machine | `Temporal` (local) / event-driven FSM | Crash-proof step recovery & retries |
| 4 | **Rules & Optimization** | Python rule checks | `OPA` (local) + `OR-Tools` | Versioned safety policies + optimal packing |
| 5 | **ML Decision** | `LightGBM` / `scikit-learn` | `ONNX Runtime` / `TensorRT` | Ultra-low latency edge inference |
| 6 | **Reasoning (Why)** | `SHAP` + template | Deterministic rules + `SHAP` | Fast, auditable, zero-network rationale |
| 7 | **Pre-Action Safety** | `pytest` sanity checks | Local `Digital Twin` / bounds verifier | Catch bad placements before triggering |
| 8 | **Actuator Trigger** | `Redis` Queue / local socket | Local `MQTT` / `gRPC` + idempotency key | Guaranteed ordered trigger delivery |
| 9 | **Confirm & Local Log** | `SQLite` + retry flag | Local verification + buffered event log | Offline-safe commit & sync on reconnect |
| 10 | **Local Health** | `structlog` | Local metrics + edge watchdog | Instant fault detection & safe halt |

---

## 2. Cloud Frameworks (Cold Path — Remote / Seconds–Minutes)

Receives only lightweight heartbeats, fault alerts, KPIs, and sampled failure cases from edge sites.

| # | Step | Startup Way | Enterprise Way | Why Upgrade |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Ingest (Edge → Cloud)** | `MQTT` bridge / `FastAPI` webhook | `MQTT` Bridge → `Apache Kafka` + `Protobuf` | Durable replay, fan-out & backpressure |
| 2 | **Stream Processing** | Simple Python worker | `Apache Flink` / `Kafka Streams` | Fleet-wide anomaly & drift detection |
| 3 | **Storage & History** | `PostgreSQL` | `Iceberg` / `Delta Lake` + `Qdrant` (cases) | Cheap long-term history + failure recall |
| 4 | **Fleet Orchestration** | `Prefect` / cron jobs | `Temporal` | Reliable multi-site jobs & OTA rollouts |
| 5 | **Retraining & Registry** | Manual scripts + `S3` | `MLflow` + automated retrain pipeline | Versioned models, A/B & rollback |
| 6 | **Model / Policy Rollout** | Manual file deploy | Staged OTA rollout (canary → fleet) | Safe updates across many sites |
| 7 | **Deep Analysis / AI** | Ad-hoc notebooks | `LangGraph` + guarded `LLM` (post-mortem) | Root-cause summaries over failure logs |
| 8 | **Observability & Alerts** | `Sentry` + basic logs | `OpenTelemetry` + `Grafana` + `Prometheus` | Cross-site health, SLA & drift dashboards |

**Runtime base (Enterprise):** `Kubernetes` in the cloud; containerized edge runtime (`Docker` / `k3s`) on-site.
