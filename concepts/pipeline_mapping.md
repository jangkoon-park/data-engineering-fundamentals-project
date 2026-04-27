# Pipeline Mapping: Concepts to Implementation

## Overview

This document maps the core data engineering concepts covered in this project  
to the actual pipeline implementation: **NiFi → Airflow → Elasticsearch**.

The goal is to make the connection explicit —  
not just what the pipeline does, but why each component was placed where it is,  
and what design principles it reflects.

---

## Pipeline Architecture

```text
[Source Data]
      │
      ▼
┌─────────────┐
│  Apache     │  ← Ingestion Layer
│  NiFi       │
└─────────────┘
      │ (files)
      ▼
┌─────────────┐
│  Apache     │  ← Batch Processing / Transformation Layer
│  Airflow    │
└─────────────┘
      │ (schema-normalized files)
      ▼
┌─────────────┐
│ Elasticsearch│  ← Serving Layer
└─────────────┘
```

---

## Layer-by-Layer Mapping

### Layer 1: Ingestion — Apache NiFi

| Concept | Implementation |
|---|---|
| Ingestion pattern | File-based batch ingestion |
| Source connection | Local filesystem (simulating operational data source) |
| Data format | Raw files — no transformation at this stage |
| Boundary principle | NiFi delivers raw data as-is; no business logic |

**Why NiFi for ingestion:**  
NiFi is designed for data flow management — moving data between systems reliably,  
with built-in retry, provenance tracking, and routing logic.  
It serves as the ingestion boundary: data enters the pipeline here, in its raw form.

**What NiFi does NOT do in this pipeline:**  
Transform, filter, or apply business rules.  
Those responsibilities belong to the next layer.

**Concept connection:**  
→ [Ingestion Layer](../concepts/ingestion.md)  
→ [File vs. Kafka Decision](../decisions/file_vs_kafka.md)

---

### Layer 2: Transformation — Apache Airflow

| Concept | Implementation |
|---|---|
| Processing model | Batch — scheduled DAG execution |
| Transformation type | Type casting, field normalization, schema enforcement |
| Orchestration | Airflow DAG defines task dependencies and execution order |
| Output | Schema-normalized files ready for Elasticsearch indexing |

**Why Airflow for transformation:**  
Airflow manages batch job orchestration — scheduling, dependency resolution, retry logic,  
and execution history. The DAG structure makes the transformation sequence explicit and auditable.

**Key transformation operations in this pipeline:**
- Cast string fields to appropriate types (dates, numbers, booleans)
- Normalize field names to match Elasticsearch index mapping
- Validate required fields — records with missing critical fields are flagged
- Deduplicate records by natural business key

**Why explicit schema normalization matters here:**  
Elasticsearch with dynamic mapping would infer types from the first document indexed.  
A type inconsistency in subsequent documents causes silent document rejection or mapping conflicts.  
By normalizing schema in Airflow before indexing, this failure mode is eliminated.

**Concept connection:**  
→ [Transformation Layer](../concepts/transformation.md)  
→ [Batch vs. Stream Decision](../decisions/batch_vs_stream.md)  
→ [Schema Design Decision](../decisions/schema_design.md)

---

### Layer 3: Serving — Elasticsearch

| Concept | Implementation |
|---|---|
| Serving pattern | Index-based document retrieval |
| Schema approach | Explicit index mapping defined before ingestion |
| Query interface | Elasticsearch Query DSL |
| Use case | Filtered search, aggregations, structured data exploration |

**Why Elasticsearch for serving:**  
The processed data is document-oriented and benefits from index-based retrieval.  
Elasticsearch supports both exact-match queries and full-text search,  
with aggregation capabilities that support dashboard-style queries.

**Why not a relational database for serving:**  
The schema is flexible across documents — not every record has the same fields.  
A relational model would require nullable columns or a separate schema-per-type,  
adding complexity without benefit.

**Explicit mapping — the non-negotiable design choice:**  
Before the first document is indexed, the index mapping is defined:  
field names, data types, analyzer configurations.  
This ensures consistent behavior regardless of what arrives in the data stream.

**Concept connection:**  
→ [Serving Layer](../concepts/serving.md)  
→ [Schema Design Decision](../decisions/schema_design.md)

---

## Cross-Cutting Design Principles

### 1. Clear Layer Boundaries

Each component has one responsibility:

| Component | Responsibility | What it does NOT do |
|---|---|---|
| NiFi | Move data | Transform, validate |
| Airflow | Transform data | Move, serve |
| Elasticsearch | Serve data | Process, orchestrate |

Violating these boundaries couples layers together —  
a change in one component requires changes in another.

### 2. File-Based Handoff as an Isolation Mechanism

Files between stages serve as explicit, inspectable interfaces.  
If a stage fails, the input file is still available — no data is lost, and re-processing is trivial.

This is a deliberate architectural choice over tight coupling (direct API calls between stages)  
or message-based coupling (Kafka topics between stages).

### 3. Batch Over Streaming — A Deliberate Fit

Every layer in this pipeline is batch-oriented.  
NiFi delivers files on trigger. Airflow runs on schedule. Elasticsearch is updated in bulk.

This is not a limitation — it is the correct fit for the processing requirements.  
Introducing streaming anywhere in this pipeline would add complexity without benefit.

### 4. Schema Enforcement Before Serving

The most important quality gate is at the transformation→serving boundary.  
By the time data reaches Elasticsearch, it has a known, validated structure.  
This ensures that queries return predictable results — always.

---

## Failure Scenarios and Recovery

| Failure Point | Impact | Recovery |
|---|---|---|
| NiFi fails during ingestion | Raw files not delivered | Re-trigger NiFi flow — source data is unchanged |
| Airflow DAG fails mid-run | Partially processed files | Re-run DAG for the failed interval — idempotent by design |
| Elasticsearch indexing fails | Documents not indexed | Re-send normalized files — index is overwritten, not appended |

**Key property: every stage is re-runnable.**  
This is enforced by design — transformation is idempotent, and indexing uses overwrite semantics.

---

## What This Pipeline Demonstrates

| Skill | Evidence |
|---|---|
| Ingestion design | NiFi as a bounded ingestion layer with explicit handoff |
| Orchestration | Airflow DAG with task dependencies and retry logic |
| Transformation | Schema normalization and type enforcement in Python |
| Serving design | Elasticsearch with explicit mapping and structured query layer |
| Architectural reasoning | Each decision documented with trade-off analysis |

> The pipeline is intentionally simple in tooling and complex in reasoning.  
> The value is not in the number of technologies used —  
> it's in understanding why each component is placed where it is.
