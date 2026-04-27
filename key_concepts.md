# Key Concepts

A reference document covering the foundational concepts underpinning this project.  
Each concept is explained with its practical significance — not just its definition.

---

## Change Data Capture (CDC)

### What it is

CDC captures row-level changes in a database — INSERT, UPDATE, DELETE —  
by reading the database's transaction log rather than querying the tables directly.

### Why it matters

| Approach | Problem |
|---|---|
| Full table scan | Expensive, misses deletes, impacts source system performance |
| Timestamp-based extraction | Misses hard deletes, requires reliable `updated_at` fields |
| CDC (log-based) | Captures all changes with minimal source impact |

CDC is the most complete and efficient method for replicating operational database state  
into an analytical system.

### Common implementations

- **MySQL:** Binary log (binlog)
- **PostgreSQL:** Write-Ahead Log (WAL)
- **Tools:** Debezium, AWS DMS, Fivetran

### Limitation to understand

Log-based CDC requires access to the transaction log —  
which may not be available in all cloud-managed database configurations,  
or may require specific privilege levels.

---

## Message Queues vs. Event Streaming

These are often conflated but serve different architectural roles.

### Message Queue

| Aspect | Detail |
|---|---|
| Purpose | Reliable point-to-point or pub/sub delivery |
| Consumption model | Message is consumed once and removed |
| Retention | Short — messages are deleted after acknowledgment |
| Examples | RabbitMQ, Amazon SQS, ActiveMQ |
| Best fit | Task queues, job distribution, decoupled service communication |

### Event Streaming

| Aspect | Detail |
|---|---|
| Purpose | Durable, replayable log of events |
| Consumption model | Multiple consumers can read the same event independently |
| Retention | Configurable — can retain events for days, weeks, or indefinitely |
| Examples | Apache Kafka, Amazon Kinesis, Apache Pulsar |
| Best fit | Event sourcing, audit logs, real-time analytics, multi-consumer pipelines |

### The key distinction

In a message queue, consumption removes the message.  
In event streaming, consumption reads from a position — the event remains.

This makes event streaming replayable — a critical property for:
- Re-processing historical data
- Adding new consumers without re-ingesting from the source
- Recovering from downstream failures

---

## Data Consistency and Duplication

### Why duplication happens in pipelines

| Cause | Description |
|---|---|
| At-least-once delivery | Most distributed systems guarantee delivery, not exactly-once — retries create duplicates |
| Pipeline restarts | A failed job re-processes already-completed records |
| Late data | A record arrives after its processing window and is processed again in a later run |

### Idempotency as the solution

An operation is idempotent if applying it multiple times produces the same result as applying it once.

**In pipeline design:**  
Write outputs to overwrite targets, not append targets.  
Use natural business keys for deduplication — not pipeline-generated row IDs.  
Design transformation jobs to produce identical output for identical input, every time.

### Consistency models

| Model | Guarantee |
|---|---|
| Strong consistency | All readers see the same data at the same time |
| Eventual consistency | All readers will see the same data — eventually |
| Read-your-writes | After a write, that writer can immediately read it back |

**Practical implication:**  
Batch pipelines are typically eventually consistent —  
data in the serving layer reflects the last completed batch run, not the current moment.  
This must be communicated clearly to downstream consumers (dashboards, APIs, analysts).

---

## System Boundaries and Failure Points

### Why boundaries matter

A system boundary is where one component hands off to another.  
Every boundary is a potential failure point — and a potential isolation point.

**Loose coupling at boundaries:**  
If Component A writes a file and Component B reads it,  
A and B can fail independently without affecting each other.  
B can be restarted without re-running A.

**Tight coupling at boundaries:**  
If Component A calls Component B's API directly,  
A's success depends on B's availability.  
A failure in B propagates immediately to A.

### Failure isolation in this pipeline

| Boundary | Mechanism | Failure behavior |
|---|---|---|
| Source → NiFi | File trigger | NiFi can retry independently |
| NiFi → Airflow | File handoff | Airflow reads files — NiFi failure doesn't block Airflow |
| Airflow → Elasticsearch | Bulk index | Indexing can be retried without re-transformation |

Each boundary in this pipeline is file-based —  
which means each stage can fail, recover, and re-run without cascading failures.

---

## Batch Windows and Late Data

### The batch window problem

When a batch job runs at midnight to process the previous day's data,  
it assumes all records for that day have arrived.

**Reality:** Some records arrive late — due to network delays, system backlogs, or timezone issues.

### Strategies

| Strategy | Approach |
|---|---|
| Ignore late data | Simple, but incorrect for time-sensitive reporting |
| Extend the window | Run the job with a delay (e.g., process yesterday's data at 2 AM) |
| Backfill / reprocessing | Re-run historical jobs when late data is detected |
| Watermarks (streaming) | Define a threshold beyond which late data is dropped or handled separately |

**Applied here:**  
The pipeline processes a bounded, controlled dataset —  
late data is not a concern in this environment.  
In a production system, a reprocessing strategy would be defined as part of the pipeline SLA.

---

## Orchestration vs. Execution

A distinction that matters for pipeline design:

| | Orchestration | Execution |
|---|---|---|
| Role | Manages when and in what order jobs run | Performs the actual computation |
| Examples | Airflow, Prefect, Dagster | Spark, Python scripts, dbt |
| Concern | Scheduling, dependencies, retries, monitoring | Data processing logic |

**Airflow's role in this pipeline:**  
Airflow orchestrates — it schedules and sequences the transformation jobs.  
The actual transformation logic runs in Python tasks invoked by Airflow.  
Airflow does not process data directly.

This separation means the transformation logic can be tested independently of the scheduler —  
a clean design principle for maintainable pipelines.
