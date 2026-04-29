# Data Serving

## What This Layer Does

The serving layer delivers processed data to consumers —
dashboards, APIs, analysts, or downstream applications.

> All upstream work exists to support this layer.
> If data can't be served reliably and efficiently, the pipeline has failed its purpose.

---

## Core Serving Patterns

### Batch / File-Based Serving

Pre-computed results are stored and served on request.

| Aspect     | Characteristic                                     |
| ---------- | -------------------------------------------------- |
| Latency    | High (data is only as fresh as the last batch run) |
| Complexity | Low                                                |
| Cost       | Low — compute happens once, not per query          |
| Best fit   | Reports, scheduled exports, static dashboards      |

---

### Database Query Layer (OLAP)

Consumers query a data warehouse or analytical database directly.

| Aspect      | Characteristic                                                 |
| ----------- | -------------------------------------------------------------- |
| Latency     | Seconds to minutes depending on query complexity               |
| Flexibility | High — consumers write their own queries                       |
| Governance  | Requires access control and query optimization                 |
| Best fit    | Analyst-facing tools, BI platforms (Tableau, Looker, Metabase) |

---

### Search Index Serving

Data is indexed for fast lookup and full-text search.

| Aspect             | Characteristic                                          |
| ------------------ | ------------------------------------------------------- |
| Latency            | Milliseconds — index-based retrieval                    |
| Query type         | Full-text search, filtered queries, aggregations        |
| Schema flexibility | High — documents can vary in structure                  |
| Best fit           | Log analysis, operational dashboards, search interfaces |

---

### API / Microservice Layer

A service sits between the data store and the consumer, exposing curated endpoints.

| Aspect     | Characteristic                                          |
| ---------- | ------------------------------------------------------- |
| Control    | High — API defines exactly what consumers can access    |
| Decoupling | Strong — consumers don't interact with storage directly |
| Overhead   | Requires service maintenance                            |
| Best fit   | Product-facing features, external data consumers        |

---

## Serving Layer Design Considerations

### Latency Requirements Drive Storage Choice

| Latency Target | Appropriate Serving Layer                                 |
| -------------- | --------------------------------------------------------- |
| Sub-second     | Search index, in-memory cache, pre-aggregated flat tables |
| Seconds        | OLAP database, columnar warehouse                         |
| Minutes        | Batch query, scheduled report                             |

**Principle:**
Match the serving layer to the actual latency requirement.
Over-engineering toward real-time serving when batch is sufficient adds cost and complexity with no user benefit.

---

### Pre-Aggregation vs. Query-Time Computation

| Approach               | Trade-off                                                            |
| ---------------------- | -------------------------------------------------------------------- |
| Pre-aggregated tables  | Fast serving, but less flexible — results are fixed at pipeline time |
| Query-time computation | Flexible, but slower and more expensive at scale                     |

**When to pre-aggregate:**
When the same computation is run repeatedly by multiple consumers.
Move computation upstream — run it once in the transformation layer, store the result.

**When to compute at query time:**
When consumers need ad-hoc flexibility that can't be anticipated in advance.

---

### Consistency and Freshness

Two properties that are often in tension:

* **Consistency:** All consumers see the same data at the same time
* **Freshness:** Data reflects the most recent state of the source system

In batch pipelines, a data refresh window exists — data is consistent within a run,
but there is always a lag relative to the source.

**Design implication:**
Document the freshness SLA explicitly.
Consumers should know whether they're looking at data from the last hour, last day, or last run.

---

## Applied to This Project

| Component       | Role                                                           |
| --------------- | -------------------------------------------------------------- |
| Elasticsearch   | Serving layer — indexed document store                         |
| Index mapping   | Explicitly defined before ingestion (no dynamic mapping)       |
| Query interface | Elasticsearch Query DSL for filtered retrieval and aggregation |

**Why Elasticsearch over a relational DB for serving:**
The processed data in this pipeline is semi-structured and document-oriented.
Elasticsearch provides fast index-based retrieval without requiring a fixed relational schema,
while still supporting aggregation queries that a dashboard layer would use.

Using a relational database for this workload would result in slower query performance
for search and aggregation use cases, especially on semi-structured data,
and would require more complex schema management and query optimization.

**Explicit mapping — the key design decision:**
Dynamic mapping in Elasticsearch infers field types automatically.
This is convenient but unreliable — a field that arrives as an integer in one document
and a string in the next causes a mapping conflict and fails silently or rejects the document.

By defining the index mapping before any data is indexed,
the pipeline guarantees consistent field types and predictable query behavior.

> The serving layer is the user's interface to the pipeline.
> Reliability here is non-negotiable.
