# Data Engineering Fundamentals Project

## Overview

This project demonstrates how I design real-world data pipelines
with a focus on **architectural trade-offs, system boundaries, and reliability**.

This project reflects how I approach production pipeline design —
prioritizing reliability, reproducibility, and system isolation.

Rather than summarizing theory, this repository shows:

- how data systems are structured end-to-end
- how design decisions are made — and why
- how those decisions impact pipeline reliability and maintainability

---

## What This Project Demonstrates

- Designed and documented a batch pipeline: **NiFi → Airflow → Elasticsearch**
- Evaluated file-based vs. Kafka architecture and documented the trade-off with clear rationale
- Enforced explicit schema normalization before serving to prevent Elasticsearch mapping conflicts
- Structured each layer with clear boundaries to enable independent failure recovery
- Applied idempotent transformation design to ensure safe pipeline reruns

---

## Example Scenario

Designed a batch pipeline for structured data ingestion
where **consistency, reproducibility, and failure isolation**
were more critical than real-time processing.

---

## Purpose

The goal is not to learn tools in isolation, but to demonstrate:

> how data systems are designed  
> and why certain architectural decisions are made over alternatives

This includes:

- ingestion strategies
- storage design
- transformation approaches
- serving patterns

---

## Pipeline

```text
[Source Data]
      │
      ▼
┌─────────────┐
│  Apache     │  ← Ingestion Layer
│  NiFi       │     file-based, bounded, reproducible
└─────────────┘
      │
      ▼
┌─────────────┐
│  Apache     │  ← Transformation Layer
│  Airflow    │     batch, schema normalization, idempotent
└─────────────┘
      │
      ▼
┌─────────────┐
│Elasticsearch│  ← Serving Layer
└─────────────┘     explicit mapping, index-based retrieval
```

---

## Structure

```text
data-engineering-fundamentals-project/
├── README.md
├── concepts/
│   ├── ingestion.md
│   ├── storage.md
│   ├── transformation.md
│   └── serving.md
├── decisions/
│   ├── file_vs_kafka.md
│   ├── batch_vs_stream.md
│   └── schema_design.md
├── mapping_to_pipeline/
│   └── pipeline_mapping.md
└── key_concepts.md
```

---

## Key Design Decisions

| Decision | Chosen | Alternative | Reason |
|---|---|---|---|
| Data transport | File-based (NiFi) | Kafka | No real-time requirement; reproducibility and simplicity prioritized |
| Processing model | Batch (Airflow) | Stream (Flink / Spark Streaming) | Bounded dataset; deterministic execution required |
| Schema enforcement | Explicit mapping | Elasticsearch dynamic mapping | Prevent silent mapping conflicts and document rejection |

Each decision is documented in [`decisions/`](./decisions/) with full trade-off analysis.

---

## Concepts Covered

| Layer | Topics |
|---|---|
| Ingestion | Batch vs. streaming ingestion, CDC, push vs. pull, file vs. event-based |
| Storage | Object storage, OLTP vs. OLAP, schema-on-read vs. schema-on-write, file formats |
| Transformation | Structural transformation, cleaning, business logic, idempotency, batch vs. incremental |
| Serving | Query patterns, pre-aggregation, consistency and freshness, search index serving |

Full concept documentation in [`concepts/`](./concepts/).  
Foundational reference terms in [`key_concepts.md`](./key_concepts.md).

---

## Key Takeaway

This project is not about memorizing concepts or listing tools.  
It is about:

> understanding how data systems are designed  
> and demonstrating that architectural decisions can be made — and defended

Every design choice in this pipeline has a documented reason.  
Every alternative was considered before being rejected.