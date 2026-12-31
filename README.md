# Architecture Blueprints

Modern pure-software reference architectures — one folder per use case, comparing the **Startup Way** vs. **Enterprise Way**.

No application code here — concise diagrams and framework maps for learning system design.

## Top-Level Architectures

| Reference | Scope |
| :--- | :--- |
| [architectures/README.md](./architectures/README.md) | Popular commercial & open-source architectures (EDA, batch, streaming, microservices, serverless, edge-to-cloud, lakehouse, AI) |

## Use Cases

| Use Case | Blueprint |
| :--- | :--- |
| Box Pick-and-Place (Software Flow) | [use-cases/box-pick-and-place/architecture.md](./use-cases/box-pick-and-place/architecture.md) |
| Industrial Automated Driving (Closed Environment) | [use-cases/industrial-automated-driving/architecture.md](./use-cases/industrial-automated-driving/architecture.md) |

## Structure

```text
architecture-blueprints/
├── README.md
├── architectures/
│   └── README.md
└── use-cases/
    └── <use-case>/
        └── architecture.md
```
