## Pipeline Mapping: Concepts to Implementation

## Overview

Designed a production-style data pipeline using **NiFi → Airflow → Elasticsearch**,
focusing on **reliability, reproducibility, and failure isolation**.

This document explains not just how the pipeline works, but
**what problems were solved and why each design decision was made**.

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
│  Apache     │  ← Transformation Layer
│  Airflow    │
└─────────────┘
      │ (schema-normalized files)
      ▼
┌─────────────┐
│ Elasticsearch│  ← Serving Layer
└─────────────┘
```

---

## What I Built

* Designed a **file-based ingestion pipeline using Apache NiFi** for deterministic and reproducible data delivery
* Built **Airflow DAGs** to orchestrate batch transformations with dependency management and retry logic
* Implemented **explicit schema normalization** to prevent Elasticsearch mapping conflicts
* Structured the pipeline with **clear layer boundaries** to enable independent failure recovery
* Designed the system to be **fully idempotent**, allowing safe reprocessing without duplication

---

## Problem → Solution

### 1. Mapping Conflicts in Elasticsearch

**Problem**
Elasticsearch dynamic mapping can infer incorrect field types, leading to silent document rejection.

**Solution**
Implemented schema normalization in the transformation layer before indexing.

**Result**

* Prevented mapping conflicts
* Ensured consistent query behavior

---

### 2. Pipeline Failure Recovery

**Problem**
Tightly coupled pipelines make recovery difficult when a stage fails.

**Solution**
Introduced file-based handoff between layers and idempotent processing.

**Result**

* Enabled safe reruns at any stage
* Eliminated risk of data duplication
* Simplified debugging and recovery

---

## Layer-by-Layer Design

### Ingestion — Apache NiFi

**What I implemented**

* Designed ingestion using **file-based batch delivery**
* Configured flows with retry and data provenance tracking

**Why this design**

* Real-time processing was not required
* File-based ingestion ensures deterministic behavior and reproducibility

**Key outcome**

* Reliable data delivery with clear ingestion boundaries

---

### Transformation — Apache Airflow

**What I implemented**

* Built Airflow DAGs for batch processing and task orchestration
* Implemented:

  * type casting (string → date, numeric, boolean)
  * schema normalization
  * field validation
  * deduplication logic

**Why this design**

* Needed controlled execution with dependency tracking
* Required reproducible batch processing

**Key outcome**

* Clean, validated, and consistent data before serving

---

### Serving — Elasticsearch

**What I implemented**

* Designed index-based serving layer
* Defined explicit index mappings before ingestion

**Why this design**

* Required flexible query patterns and fast retrieval
* Avoided schema inconsistency issues from dynamic mapping

**Key outcome**

* Stable query behavior and predictable search results

---

## Key Design Principles

### 1. Clear Layer Boundaries

* NiFi → ingestion only
* Airflow → transformation only
* Elasticsearch → serving only

**Impact**

* Reduced coupling
* Easier maintenance and debugging

---

### 2. File-Based Isolation

* Each stage communicates via files

**Impact**

* Failure does not propagate
* Easy to reprocess data

---

### 3. Idempotent Processing

* All transformations are re-runnable

**Impact**

* Safe retries
* No duplicate data

---

### 4. Batch-First Architecture

* Entire pipeline designed for batch execution

**Impact**

* Simpler system
* Predictable execution

---

## Failure Handling

| Failure                        | Solution             | Result             |
| ------------------------------ | -------------------- | ------------------ |
| NiFi ingestion failure         | Re-trigger ingestion | No data loss       |
| Airflow DAG failure            | Re-run DAG           | Safe recovery      |
| Elasticsearch indexing failure | Re-index data        | Consistent results |

---

> This pipeline is intentionally simple in tooling and complex in reasoning.  
> The value is not in the number of technologies used —  
> it's in understanding why each component is placed where it is.

## What This Demonstrates

* Ability to design **production-style data pipelines**
* Understanding of **architecture trade-offs (batch vs stream, file vs Kafka)**
* Experience with **failure handling and system reliability**
* Strong focus on **maintainability and system boundaries**