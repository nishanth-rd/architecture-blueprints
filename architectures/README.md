# Software Architectures

Quick reference of the most widely used architectures in commercial and open-source software.

> **Use cases** apply these building blocks to concrete problems (for example, [box-pick-and-place](../use-cases/box-pick-and-place/architecture.md) and [industrial-automated-driving](../use-cases/industrial-automated-driving/architecture.md)).

## Reference Table

| Category | Architecture | Core Flow | Best For | Startup / Simple | Enterprise / Scale | Watch Out |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Data & Processing** | **Event-Driven (EDA)** | Producer → Broker → Consumer(s) | Loose coupling, async work, traffic spikes | RabbitMQ / NATS / Redis Streams | Kafka / Redpanda + Schema Registry | Harder debugging & duplicate events |
| **Data & Processing** | **Batch Pipeline Processing** | Extract → Transform → Load (scheduled) | Bulk ETL, billing, nightly reports | Prefect / cron + DuckDB + dbt | Airflow + Spark + dbt | High latency (minutes to hours) |
| **Data & Processing** | **Stream Processing** | Continuous Events → Window/Transform → Sink | Real-time alerts, fraud, metrics | Redpanda + Bytewax / Faust | Flink / Kafka Streams | Stateful ops & late-arriving data |
| **Data & Processing** | **Lambda / Kappa** | Batch + Stream merge (or Stream-only replay) | Real-time views + full history rebuilds | Postgres + cron rollup | Kafka + Flink + Iceberg (Kappa) | Lambda duplicates transform logic |
| **Data & Processing** | **Lakehouse (Medallion)** | Bronze (raw) → Silver (clean) → Gold (curated) | Unified BI, analytics, and ML training | DuckDB + Parquet on S3 | Spark + Iceberg / Delta Lake + Trino | Small-file & governance overhead |
| **Service & App** | **Modular Monolith** | Single deployable with strict module boundaries | Fast delivery, small–medium teams | FastAPI / Django / Rails | Spring Modulith / Go workspace | Needs discipline to avoid coupling |
| **Service & App** | **Microservices** | API Gateway → Independent domain services | Large orgs, independent deploy & scale | Don't start here | Kubernetes + gRPC + Envoy / Kong | Network latency & distributed ops |
| **Service & App** | **Serverless (FaaS)** | Trigger → Ephemeral Function → Output | Spiky traffic, event glue, zero server ops | Cloud Run / Cloudflare Workers | AWS Lambda + EventBridge / SQS | Cold starts & vendor lock-in |
| **Service & App** | **Request-Driven (API)** | Client → API Server → DB → Response | Sync CRUD, web/mobile apps | REST (OpenAPI) + Postgres | REST / GraphQL + gRPC + API Gateway | Cascading failures if chained deeply |
| **Service & App** | **CQRS & Event Sourcing** | Commands → Event Log → Read Projections | Audit trails, heavy read/write mismatch | Postgres + audit log table | EventStoreDB / Kafka + read replicas | Eventual consistency & schema evolution |
| **Service & App** | **Hexagonal / Clean** | Core Domain ← Ports → Swappable Adapters | Testable business logic, swappable I/O | Simple package folders | Strict interface layers & DI | Overkill for thin CRUD apps |
| **Coordination** | **Saga** | Multi-step workflow + compensating rollbacks | Distributed transactions across services | DB transaction (single service) | Temporal / Step Functions (orchestrated) or Kafka (choreographed) | Partial failures need idempotency |
| **Edge & Modern AI** | **Edge-to-Cloud (Hot / Cold)** | Edge (ms control) → Cloud (telemetry & OTA) | Robotics, IoT, factories, offline-first | MQTT + Docker + Grafana Cloud | k3s + MQTT→Kafka + OpenTelemetry | Fleet sync & firmware rollout |
| **Edge & Modern AI** | **RAG / Agentic AI Pipeline** | Query → Retrieve → LLM + Tools → Verify | Grounded Q&A, copilots, automation | pgvector + FastAPI + SDK | Qdrant / Milvus + LangGraph + vLLM + Evals | Hallucinations, latency & token cost |

## Requirement → Recommended Approach

| Requirement | Recommended Approach |
| :--- | :--- |
| Trigger an action when something happens | Event-driven |
| Process millions of events continuously | Stream processing |
| Coordinate multiple business steps | `Temporal` |
| Analyze continuous data streams | `Flink` |
| Move data between systems | `NiFi` |
| Execute AI reasoning workflows | `LangGraph` |
| Connect SaaS applications | `n8n` |
| Store and distribute event streams | `Kafka` |

## Framework Quick Reference

| Framework | Primary Purpose |
| :--- | :--- |
| `NiFi` | Collect, route, and transform data |
| `Flink` | Process streaming data in real time |
| `Temporal` | Orchestrate reliable business workflows |
| `LangGraph` | Orchestrate AI agents |
| `n8n` | Automate business tasks and app integrations |
| `Kafka` / `Redpanda` | Store, replay, and distribute event streams |
| `MQTT` (`EMQX` / `HiveMQ`) | Lightweight pub/sub messaging for edge and IoT devices |
| `ZeroMQ` | Ultra-low-latency local inter-process messaging |
| `RabbitMQ` / `NATS` | Queue and route async messages between services |
| `Airflow` / `Prefect` | Schedule and monitor batch pipelines |
| `Spark` | Process large-scale distributed batch and stream data |
| `dbt` | Transform and test SQL analytics models |
| `Iceberg` / `Delta Lake` | Open table formats for reliable data lakehouses |
| `OPA` | Enforce versioned policy and safety rules (`allow / deny`) |
| `OR-Tools` | Solve constraint and route optimization problems |
| `SHAP` | Explain which input features drove an ML decision |
| `ONNX Runtime` / `TensorRT` | Run fast ML inference on edge and GPU devices |
| `MLflow` | Track experiments, model versions, and rollouts |
| `Qdrant` / `pgvector` | Store and search vector embeddings for AI/RAG |
| `Redis` | High-speed in-memory cache, state, and lightweight queues |
| `SQLite` | Lightweight embedded local database (offline-safe) |
| `gRPC` | Fast, typed binary RPC between services |
| `Kubernetes` / `k3s` | Run and scale containers in cloud and edge |
| `OpenTelemetry` | Standardize traces, metrics, and log collection |
| `Prometheus` / `Grafana` | Collect metrics, alert, and visualize dashboards |

## Orchestration Categories

| Category | Purpose | Popular Tools |
| :--- | :--- | :--- |
| AI agent orchestration | Coordinate intelligent agents | LangGraph, CrewAI, Microsoft Agent Framework |
| Workflow automation | Connect applications and business processes | n8n, Zapier, Power Automate |
| Data orchestration | Schedule and coordinate data pipelines | Apache Airflow, Dagster, Prefect |
| Durable workflow orchestration | Manage long-running, failure-resistant workflows | Temporal, Azure Durable Functions |
| Infrastructure orchestration | Deploy and manage application workloads | Kubernetes, Argo Workflows |
| Service / business process orchestration | Coordinate microservices & approvals | AWS Step Functions, Camunda, Conductor |
| ML pipeline orchestration | Coordinate training, eval, and model rollouts | Kubeflow, Metaflow, ZenML |
| Edge / fleet orchestration | Deploy and update workloads across devices | k3s, AWS IoT Greengrass, Balena |

## Choosing Quickly

- **Start simple:** Modular Monolith + Request-Driven API + one database.
- **Add async decoupling:** Event-Driven (`RabbitMQ`/`NATS` → `Kafka`).
- **Need real-time + history:** Stream Processing (`Flink`) + Lakehouse (`Iceberg`/`Delta`).
- **Multi-step workflows that must survive crashes:** Orchestrated Saga (`Temporal`).
- **Physical / low-latency devices:** Edge-to-Cloud (Hot Path local, Cold Path cloud).
