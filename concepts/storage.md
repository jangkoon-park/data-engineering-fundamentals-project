# Storage Systems

## What This Layer Does

Storage is where data lives between pipeline stages.  
The design of the storage layer determines **how data is accessed, how long it's retained, and how well the system scales**.

> Storage is not passive. The choice of storage system shapes every query pattern downstream.

---

## Core Storage Categories

### Object Storage

Stores data as files (CSV, JSON, Parquet, Avro) in a flat namespace.

| Aspect | Characteristic |
|---|---|
| Examples | S3, GCS, Azure Blob, local filesystem |
| Access pattern | File-level reads and writes |
| Schema | Schema-on-read — structure is interpreted at query time |
| Cost | Low per GB |
| Best fit | Raw data lake, staging area, archival |

**Trade-off:**  
Object storage is cheap and flexible, but queries require full file scans unless combined with a columnar format like Parquet and a query engine like Spark or Athena.

---

### Relational Databases (OLTP)

Row-oriented storage optimized for transactional workloads.

| Aspect | Characteristic |
|---|---|
| Examples | PostgreSQL, MySQL, Oracle |
| Access pattern | Row-level reads and writes |
| Schema | Schema-on-write — enforced at insert time |
| Strength | ACID compliance, joins, referential integrity |
| Best fit | Operational systems, transactional data |

**Why not for analytics:**  
OLTP databases scan entire rows even when only a few columns are needed.  
For large-scale analytical queries, this is inefficient.

---

### Columnar / Analytical Databases (OLAP)

Column-oriented storage optimized for aggregation and analytical queries.

| Aspect | Characteristic |
|---|---|
| Examples | BigQuery, Redshift, ClickHouse, DuckDB |
| Access pattern | Column-level scans across large datasets |
| Strength | Fast aggregations, compression, vectorized execution |
| Best fit | Dashboards, reporting, large-scale analytics |

**Why columnar is faster for analytics:**  
Reading only the columns a query needs — instead of full rows — dramatically reduces I/O.  
Compression is also more effective on homogeneous column data.

---

### Search / Document Stores

Optimized for full-text search and flexible document retrieval.

| Aspect | Characteristic |
|---|---|
| Examples | Elasticsearch, OpenSearch, MongoDB |
| Access pattern | Index-based lookup, full-text search |
| Schema | Flexible — documents can vary in structure |
| Best fit | Log analysis, search interfaces, semi-structured data |

---

## Schema-on-Read vs. Schema-on-Write

This is one of the most consequential storage design decisions.

| | Schema-on-Write | Schema-on-Read |
|---|---|---|
| When schema is applied | At insert time | At query time |
| Data quality enforcement | Early — errors caught at ingestion | Late — errors surface at query time |
| Flexibility | Lower | Higher |
| Query performance | Generally faster | Depends on file format and engine |
| Typical storage | RDBMS, data warehouses | Data lakes, object storage |

**Principle:**  
Schema-on-write is safer when data quality is critical and structure is stable.  
Schema-on-read is better when schema evolves frequently or data sources are heterogeneous.

In this project, explicit schema normalization is applied in the transformation layer —  
combining the flexibility of raw file storage with enforced structure before serving.

---

## Storage Layer Design Principles

**1. Separate raw from processed**  
Raw data should be preserved as-is. Processed data lives in a separate layer.  
This allows reprocessing without re-ingestion.

**2. Match storage to access pattern**  
Don't use a relational DB where object storage fits.  
Don't use object storage where indexed lookup is required.

**3. Format matters**  
- CSV: human-readable, no schema enforcement, no compression
- JSON: flexible, verbose, poor for large-scale analytics
- Parquet: columnar, compressed, optimized for analytical engines

---

## Applied to This Project

| Stage | Storage Used | Reason |
|---|---|---|
| Raw data | Local filesystem (flat files) | Simplicity, reproducibility, no external dependency |
| Processed data | Structured files post-transformation | Explicit schema normalization before serving |
| Serving layer | Elasticsearch | Index-based retrieval, flexible document model |

**Design rationale:**  
The pipeline uses file-based storage deliberately.  
In a production system, S3 + Parquet would be the natural choice for the intermediate layer.  
Here, local files serve the same structural role while keeping the environment self-contained.
