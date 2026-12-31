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

## Choosing Quickly

- **Start simple:** Modular Monolith + Request-Driven API + one database.
- **Add async decoupling:** Event-Driven (`RabbitMQ`/`NATS` → `Kafka`).
- **Need real-time + history:** Stream Processing (`Flink`) + Lakehouse (`Iceberg`/`Delta`).
- **Multi-step workflows that must survive crashes:** Orchestrated Saga (`Temporal`).
- **Physical / low-latency devices:** Edge-to-Cloud (Hot Path local, Cold Path cloud).
