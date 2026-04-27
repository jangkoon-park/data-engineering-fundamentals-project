# Design Decision: File-Based Pipeline vs. Kafka (Message Streaming)

## Decision Summary

**Chosen approach:** File-based pipeline via Apache NiFi  
**Alternative considered:** Apache Kafka (event streaming)  
**Reason:** Batch processing requirements, reproducibility priority, local environment constraints

---

## The Core Question

> How should data move between pipeline stages?

Two fundamentally different models exist:

1. **File transfer** — data is written to a file, picked up by the next stage
2. **Event streaming** — data is published as events to a broker, consumed continuously

The choice between them is not about which is more advanced.  
It's about which fits the actual requirements.

---

## File-Based Pipeline

Data moves as files between stages.  
Each stage reads from a file, processes it, and writes output to a file for the next stage.

### Characteristics

| Aspect | Detail |
|---|---|
| Coupling | Loose — stages don't need to be running simultaneously |
| Reproducibility | High — files persist and can be re-read |
| Latency | Batch — minutes to hours |
| Operational complexity | Low |
| Failure recovery | Re-run from the failed file |
| Tooling | NiFi, Airflow, cron + scripts |

### Strengths

- **Decoupled execution:** Producer and consumer don't need to be active at the same time
- **Easy replay:** Files don't disappear after consumption — re-processing is trivial
- **Debuggable:** Inspect the file at any stage to understand pipeline state
- **Self-contained:** No broker infrastructure required

### Limitations

- **Latency:** Not suitable for sub-minute data freshness requirements
- **Scalability:** Large file volumes require careful partitioning and management
- **No built-in ordering guarantees across files**

---

## Kafka (Event Streaming)

Data is published as discrete events to Kafka topics.  
Consumers read from topics continuously, processing events as they arrive.

### Characteristics

| Aspect | Detail |
|---|---|
| Coupling | Loose (via broker), but consumers must manage offset state |
| Reproducibility | Possible — Kafka retains messages by configured retention period |
| Latency | Near real-time — milliseconds to seconds |
| Operational complexity | High |
| Failure recovery | Replay from offset — but requires offset management design |
| Tooling | Kafka, Kafka Streams, Flink, Spark Structured Streaming |

### Strengths

- **Low latency:** Events are available to consumers almost immediately after production
- **Fan-out:** Multiple consumer groups can read the same topic independently
- **High throughput:** Designed for millions of events per second
- **Decoupled at scale:** Producers and consumers are fully independent via the broker

### Limitations

- **Operational overhead:** Kafka requires broker management, partition tuning, consumer group coordination
- **Offset management:** Consumers must track their position — failure handling is non-trivial
- **Testing complexity:** Harder to reproduce a specific state for debugging
- **Overkill for batch:** If data doesn't need to be processed in real-time, Kafka adds complexity without benefit

---

## Trade-off Comparison

| Dimension | File-Based | Kafka |
|---|---|---|
| Latency | Minutes to hours | Milliseconds to seconds |
| Reproducibility | Native — files persist | Possible within retention window |
| Operational complexity | Low | High |
| Debugging | Inspect file directly | Requires consumer replay or tooling |
| Scalability | Limited by file system | Designed for high-throughput scale |
| Infrastructure dependency | None (local FS or object store) | Broker cluster required |
| Best fit | Batch, bounded datasets, local/dev environments | Real-time, high-volume, event-driven systems |

---

## Decision Rationale for This Project

**Batch processing is the requirement.**  
Data in this pipeline is processed on a schedule — not in real-time.  
There is no business requirement for sub-minute latency.

**Reproducibility is the priority.**  
Files persist between runs.  
If a stage fails, the input file is still there — rerun without re-ingestion.  
With Kafka, reproducing a specific pipeline state requires careful offset management.

**Local environment — no broker infrastructure.**  
Running Kafka locally adds ZooKeeper or KRaft, broker configuration, and consumer group management.  
None of this overhead is justified when the same pipeline can run with files and Airflow.

**Isolation of system boundaries.**  
File-based handoff between NiFi → Airflow → Elasticsearch makes each stage independently observable.  
Each boundary is a file that can be inspected, validated, and re-fed.

> **Kafka would be the right choice if:**  
> - Data needed to be processed within seconds of arrival  
> - Multiple independent consumers needed to read the same data stream  
> - Data volume exceeded what batch file processing could handle  
>
> None of these conditions apply here.
