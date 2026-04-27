# Data Ingestion

## What This Layer Does

Ingestion is the entry point of a data pipeline.  
It moves data from source systems into the platform — reliably, consistently, and without transformation.

> Ingestion does not transform. It delivers.  
> Keeping this boundary clear reduces coupling and isolates failure.

---

## Key Design Decisions at Ingestion

Before choosing a tool or pattern, three questions drive the design:

1. **How does the source expose data?** (push vs pull, file vs API vs DB)
2. **How frequently does the data change?** (real-time vs periodic)
3. **What does the downstream layer expect?** (raw files, events, records)

The answers to these determine everything else.

---

## Ingestion Patterns

### Batch Ingestion

Collects and transfers data at scheduled intervals.

| Aspect | Characteristic |
|---|---|
| Trigger | Time-based (cron, scheduler) |
| Latency | Minutes to hours |
| Complexity | Low |
| Failure recovery | Straightforward — re-run the interval |
| Best fit | Reporting pipelines, daily aggregations, bounded datasets |

**When to choose batch:**  
When downstream consumers don't need real-time data, and operational simplicity matters more than latency.

---

### Streaming / Event-Based Ingestion

Processes data continuously as events arrive.

| Aspect | Characteristic |
|---|---|
| Trigger | Event-driven |
| Latency | Milliseconds to seconds |
| Complexity | High — requires consumer groups, offset management, ordering guarantees |
| Failure recovery | Replay from offset, but requires careful design |
| Best fit | Fraud detection, live dashboards, IoT, user activity tracking |

**When to choose streaming:**  
When latency is a business requirement, not just a preference.  
Streaming adds significant operational overhead — don't introduce it without a clear reason.

---

### Change Data Capture (CDC)

Captures row-level changes (INSERT / UPDATE / DELETE) directly from a database's transaction log.

| Aspect | Characteristic |
|---|---|
| Source | Database transaction log (binlog, WAL) |
| Latency | Near real-time |
| Impact on source | Minimal — log-based CDC doesn't query the source |
| Use case | Replicating operational databases to analytics systems |

**Why CDC over full extraction:**  
Full table scans are expensive and miss deletes.  
CDC captures the actual change events — more efficient and more complete.

**Limitation:**  
CDC requires access to the DB transaction log, which may not always be available (cloud-managed DBs, permission constraints).

---

## Ingestion vs. Transformation: Why the Boundary Matters

A common mistake is embedding transformation logic in the ingestion layer.

**Problem:**  
If ingestion transforms data, failures become harder to diagnose.  
Is the issue in extraction, conversion, or delivery?

**Principle applied in this project:**  
The ingestion layer delivers raw data as-is.  
All normalization and business logic happens downstream — in the transformation layer.

This makes the pipeline easier to debug, replay, and extend.

---

## Applied to This Project

| Component | Role |
|---|---|
| Apache NiFi | Ingestion layer — monitors source directory, routes files to processing layer |
| Source | Structured flat files (CSV) representing operational data |
| Output | Raw files delivered to Airflow transformation layer without modification |

**Why file-based batch over a message broker (Kafka):**  
File-based ingestion and streaming are not the same axis.  
Streaming systems like Kafka can also output to files — but they introduce broker infrastructure, offset management, and consumer group coordination that this pipeline does not need.

In this pipeline, batch processing is intentional.  
NiFi delivers files on a scheduled trigger — no broker, no persistent topic, no consumer state.  
This isolates system boundaries cleanly and makes the pipeline fully reproducible.

> If the requirement were sub-minute latency with multiple independent consumers,  
> Kafka would be the right choice.  
> Neither condition applies here — so it wasn't introduced.