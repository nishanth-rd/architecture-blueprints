# Box Pick-and-Place: Startup vs. Enterprise Software Architecture

> Pure software only (no robotics frameworks). No code — architecture learning guide.

| # | Step | Startup Way | Enterprise Way | Why Upgrade |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Sense** | `MQTT` / `WebSockets` + `Protobuf` | `Kafka` + `Protobuf` + `Flink` | Real-time streaming + strict schema |
| 2 | **Memory / Features** | `PostgreSQL` | `Feast` (`Redis` + `Iceberg`) + `Qdrant` | Fast online features + past-case recall |
| 3 | **Orchestrator** | `Prefect` / `LangGraph` | `Temporal` | Crash-proof durable workflows + sagas |
| 4 | **Rules & Optimization** | Python rule checks | `OPA` + `OR-Tools` | Versioned safety policies + optimal packing |
| 5 | **ML Decision** | `LightGBM` / `scikit-learn` | `Ray Serve` + `Triton` | Autoscaled serving + shadow/A-B deploys |
| 6 | **Reasoning (Why)** | `SHAP` + template | `LangGraph` + `SHAP` + guarded `LLM` | Math attribution + context narrative |
| 7 | **Pre-Action Safety** | `pytest` sanity checks | Software `Digital Twin` | Simulate placement before firing triggers |
| 8 | **Actuator Trigger** | `Redis` Queue + Webhook | `Kafka` Command Topic + DLQ | Idempotent delivery + failure isolation |
| 9 | **Confirm & Learn** | `PostgreSQL` + manual retrain | `Flink` + `Iceberg` + `MLflow` | Live verification + auto drift retraining |
| 10 | **Observability** | `structlog` + `Sentry` | `OpenTelemetry` + `Grafana` + `Langfuse` | End-to-end event, ML & AI tracing |

**Runtime base (Enterprise):** `Kubernetes` runs all services with autoscaling and canary rollouts.
