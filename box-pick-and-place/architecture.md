# Box Pick-and-Place: Connected Software Architectures

> Pure software only (no robotics frameworks). Same **10 steps** in both diagrams — each block names the **best framework** for that role. No code — learning guide only.

---

## 1. Startup Way (Fast & Simple)

```mermaid
flowchart TD
    subgraph S1["1. Sense"]
        T1["Best: FastAPI + Pydantic"]
    end
    subgraph S2["2. Memory / Features"]
        T2["Best: PostgreSQL"]
    end
    subgraph S3["3. Orchestrator"]
        T3["Best: Prefect or LangGraph"]
    end
    subgraph S4["4. Rules & Optimization"]
        T4["Best: Python Rule Checks"]
    end
    subgraph S5["5. ML Decision"]
        T5["Best: LightGBM (or scikit-learn)"]
    end
    subgraph S6["6. Reasoning (Why)"]
        T6["Best: SHAP + Template"]
    end
    subgraph S7["7. Pre-Action Safety"]
        T7["Best: pytest Sanity Checks"]
    end
    subgraph S8["8. Actuator Trigger"]
        T8["Best: Redis Queue + Webhook"]
    end
    subgraph S9["9. Confirm & Learn"]
        T9["Best: PostgreSQL + Manual Retrain"]
    end
    subgraph S10["10. Observability (All Steps)"]
        T10["Best: structlog + Sentry"]
    end

    T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> T7 --> T8 --> T9
    T9 -->|"Seated OK: Reset"| T1
    T9 -.->|"Misaligned: Retry"| T3
    T7 -.->|"Blocked: Re-plan"| T3
    T10 -.->|"Logs & Alerts"| T3
```

---

## 2. Enterprise Way (Advanced & Scalable)

```mermaid
flowchart TD
    subgraph E1["1. Sense"]
        N1["Best: Apache Kafka + Protobuf + Flink"]
    end
    subgraph E2["2. Memory / Features"]
        N2["Best: Feast (Redis + Iceberg) + Qdrant"]
    end
    subgraph E3["3. Orchestrator"]
        N3["Best: Temporal"]
    end
    subgraph E4["4. Rules & Optimization"]
        N4["Best: OPA + OR-Tools"]
    end
    subgraph E5["5. ML Decision"]
        N5["Best: Ray Serve + Triton (XGBoost / PyTorch)"]
    end
    subgraph E6["6. Reasoning (Why)"]
        N6["Best: LangGraph + SHAP + Guarded LLM"]
    end
    subgraph E7["7. Pre-Action Safety"]
        N7["Best: Software Digital Twin"]
    end
    subgraph E8["8. Actuator Trigger"]
        N8["Best: Kafka Command Topic + DLQ"]
    end
    subgraph E9["9. Confirm & Learn"]
        N9["Best: Flink + Iceberg + MLflow"]
    end
    subgraph E10["10. Observability (All Steps)"]
        N10["Best: OpenTelemetry + Grafana + Langfuse"]
    end

    N1 --> N2 --> N3 --> N4 --> N5 --> N6 --> N7 --> N8 --> N9
    N9 -->|"Seated OK: Reset"| N1
    N9 -.->|"Misaligned: Retry"| N3
    N7 -.->|"Sim Fail: Re-plan"| N3
    N2 -.->|"Past Cases (RAG)"| N6
    N9 -.->|"Auto Retrain"| N5
    N10 -.->|"Traces & AI Audit"| N3
```

**Runtime base (Enterprise):** `Kubernetes` runs all services with autoscaling and canary rollouts.

---

## Quick Reference: Same 10 Steps

| # | Step | Startup Way | Enterprise Way | Why Upgrade |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Sense** | `FastAPI` + `Pydantic` | `Kafka` + `Protobuf` + `Flink` | Real-time streaming + strict schema |
| 2 | **Memory / Features** | `PostgreSQL` | `Feast` (`Redis` + `Iceberg`) + `Qdrant` | Fast online features + past-case recall |
| 3 | **Orchestrator** | `Prefect` / `LangGraph` | `Temporal` | Crash-proof durable workflows + sagas |
| 4 | **Rules & Optimization** | Python rule checks | `OPA` + `OR-Tools` | Versioned safety policies + optimal packing |
| 5 | **ML Decision** | `LightGBM` / `scikit-learn` | `Ray Serve` + `Triton` | Autoscaled serving + shadow/A-B deploys |
| 6 | **Reasoning (Why)** | `SHAP` + template | `LangGraph` + `SHAP` + guarded `LLM` | Math attribution + context narrative |
| 7 | **Pre-Action Safety** | `pytest` sanity checks | Software `Digital Twin` | Simulate placement before firing triggers |
| 8 | **Actuator Trigger** | `Redis` Queue + Webhook | `Kafka` Command Topic + DLQ | Idempotent delivery + failure isolation |
| 9 | **Confirm & Learn** | `PostgreSQL` + manual retrain | `Flink` + `Iceberg` + `MLflow` | Live verification + auto drift retraining |
| 10 | **Observability** | `structlog` + `Sentry` | `OpenTelemetry` + `Grafana` + `Langfuse` | End-to-end event, ML & AI tracing |
