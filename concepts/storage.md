# Storage Systems

## Overview

Designed the storage strategy for a batch data pipeline, balancing **flexibility, cost, and query performance**.

The storage layer determines how data is accessed, how long it is retained, and how the system scales.

> Storage is not passive — the choice of storage system directly shapes downstream query patterns.

---

## Core Storage Categories

### Object Storage

Stores data as files (CSV, JSON, Parquet, Avro) in a flat namespace.

| Aspect         | Characteristic                                       |
| -------------- | ---------------------------------------------------- |
| Examples       | S3, GCS, Azure Blob, local filesystem                |
| Access pattern | File-level reads and writes                          |
| Schema         | Schema-on-read — structure interpreted at query time |
| Cost           | Low per GB                                           |
| Best fit       | Raw data lake, staging, archival                     |

**Trade-off**
Cheap and flexible, but inefficient for queries without columnar formats (e.g., Parquet) and query engines.

---

### Relational Databases (OLTP)

Row-oriented storage optimized for transactional workloads.

| Aspect         | Characteristic                     |
| -------------- | ---------------------------------- |
| Examples       | PostgreSQL, MySQL, Oracle          |
| Access pattern | Row-level reads and writes         |
| Schema         | Schema-on-write                    |
| Strength       | ACID, joins, referential integrity |
| Best fit       | Operational systems                |

**Limitation for analytics**
Full row scans are inefficient for large-scale analytical queries.

---

### Columnar / Analytical Databases (OLAP)

Column-oriented storage optimized for analytics.

| Aspect         | Characteristic                         |
| -------------- | -------------------------------------- |
| Examples       | BigQuery, Redshift, ClickHouse, DuckDB |
| Access pattern | Column-level scans                     |
| Strength       | Fast aggregation, compression          |
| Best fit       | Reporting, dashboards                  |

---

### Search / Document Stores

Optimized for search and flexible document retrieval.

| Aspect         | Characteristic                     |
| -------------- | ---------------------------------- |
| Examples       | Elasticsearch, OpenSearch, MongoDB |
| Access pattern | Index-based lookup                 |
| Schema         | Flexible                           |
| Best fit       | Search, logs, semi-structured data |

---

## Schema-on-Read vs. Schema-on-Write

|              | Schema-on-Write  | Schema-on-Read  |
| ------------ | ---------------- | --------------- |
| When applied | Insert time      | Query time      |
| Data quality | Early validation | Late validation |
| Flexibility  | Lower            | Higher          |
| Performance  | Faster           | Depends         |

**Design decision in this project**
Applied schema normalization in the transformation layer to combine:

* flexibility of raw storage
* stability of structured serving

---

## Storage Design Principles

### 1. Separate Raw and Processed Data

* Raw data preserved as-is
* Processed data stored separately

→ Enables safe reprocessing

---

### 2. Match Storage to Access Pattern

* Object storage for files
* Index-based storage for search

→ Avoids misuse of systems

---

### 3. Format Matters

* CSV → simple but no schema enforcement
* JSON → flexible but inefficient
* Parquet → optimized for analytics

---

## Applied to This Project

I designed a **file-based storage strategy** to ensure reproducibility and failure isolation.

| Stage          | Storage Used     | Reason                              |
| -------------- | ---------------- | ----------------------------------- |
| Raw data       | Local filesystem | Simple, reproducible, no dependency |
| Processed data | Structured files | Schema normalization before serving |
| Serving layer  | Elasticsearch    | Fast indexed retrieval              |

**Result**

* Enabled safe reprocessing
* Simplified debugging
* Reduced system complexity
* Removed dependency on external storage systems

---

## Final Note

This design reflects **production-oriented thinking** —
choosing the simplest architecture that satisfies reliability and scalability requirements.
