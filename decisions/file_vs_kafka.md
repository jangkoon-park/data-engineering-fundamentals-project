# Design Decision: File-Based Pipeline vs. Kafka (Message Streaming)

## Decision Summary

**Chosen approach:** File-based pipeline via Apache NiFi
**Alternative considered:** Apache Kafka (event streaming)
**Reason:** Batch processing requirements, reproducibility priority, no justification for broker infrastructure

---

## The Core Question

> How should data move between pipeline stages?

Two fundamentally different models exist:

1. **File transfer** — data is written to a file, picked up by the next stage
2. **Event streaming** — data is published as events to a broker, consumed continuously

The choice is not about which is more advanced.
It is about which fits the actual system requirements.

---

## File-Based Pipeline

Data moves as files between stages.
Each stage reads from a file, processes it, and writes output to a file for the next stage.

### Characteristics

| Aspect                 | Detail                                                 |
| ---------------------- | ------------------------------------------------------ |
| Coupling               | Loose — stages don't need to be running simultaneously |
| Reproducibility        | High — files persist and can be re-read                |
| Latency                | Batch — minutes to hours                                |
| Operational complexity | Low                                                    |
| Failure recovery       | Re-run from the failed file                            |
| Tooling                | NiFi, Airflow, cron + scripts                          |

### Strengths

* **Decoupled execution:** Producer and consumer operate independently
* **Easy replay:** Files remain available after processing
* **Debuggable:** Each stage output can be directly inspected
* **Simple architecture:** No broker infrastructure required

### Limitations

* **Latency:** Not suitable for near real-time use cases
* **Scalability:** Requires partitioning strategy for large datasets
* **Ordering:** No global ordering guarantee across files

---

## Kafka (Event Streaming)

Data is published as events to Kafka topics and consumed continuously.

### Characteristics

| Aspect                 | Detail                                                  |
| ---------------------- | ------------------------------------------------------- |
| Coupling               | Loose via broker, but offset state must be managed      |
| Reproducibility        | Possible within retention window                        |
| Latency                | Milliseconds to seconds                                 |
| Operational complexity | High                                                    |
| Failure recovery       | Offset replay (requires design)                         |
| Tooling                | Kafka, Kafka Streams, Flink, Spark Structured Streaming |

### Strengths

* **Low latency:** Near real-time processing
* **Fan-out:** Multiple consumers can read independently
* **High throughput:** Scales to large event volumes
* **Decoupling at scale:** Broker separates producers and consumers

### Limitations

* **Operational overhead:** Broker, partitions, consumer groups
* **Offset management complexity**
* **Difficult debugging:** Requires replay or tooling
* **Unnecessary for batch workloads**

---

## Trade-off Comparison

| Dimension       | File-Based        | Kafka                   |
| --------------- | ----------------- | ----------------------- |
| Latency         | Minutes to hours  | Milliseconds to seconds |
| Reproducibility | Native            | Retention-dependent     |
| Complexity      | Low               | High                    |
| Debugging       | Direct inspection | Replay required         |
| Scalability     | Limited           | High                    |
| Infrastructure  | None              | Required                |
| Best fit        | Batch pipelines   | Real-time systems       |

---

## Decision Rationale for This Project

**Batch processing requirement.**
Data is processed on a schedule — not continuously.

**Reproducibility is critical.**
Files persist between stages, enabling deterministic reruns.

**No justification for broker infrastructure.**
Kafka requires broker setup, partition configuration, and consumer group management.
This overhead is only justified when the pipeline genuinely requires real-time event distribution.
This pipeline does not.

**Clear system boundaries.**
File-based handoff (NiFi → Airflow → Elasticsearch) creates observable and testable boundaries.

---

## Practical Implication in This Pipeline

In this pipeline, ingestion is file-based via NiFi and downstream processing is executed in batch via Airflow.

If Kafka had been used:

* Reprocessing failed data would require offset replay logic instead of simple reruns
* Debugging would require reconstructing consumer state rather than inspecting files
* Elasticsearch indexing consistency could be affected by partial or out-of-order event consumption, **leading to mapping conflicts or inconsistent search results**

File-based processing ensures:

* deterministic input boundaries per batch run
* simple recovery using file-level reruns
* transparent inspection of intermediate data between pipeline stages

---

> **Kafka would be the right choice if:**
>
> * Data must be processed in near real-time
> * Multiple independent consumers need the same data stream
> * Throughput requirements exceed batch processing capacity
>
> None of these conditions apply here.
> File-based processing is the correct architectural choice.

---

## Update — Alternative Implemented for Comparison

This decision was re-examined by actually building the alternative: see
[`data-engineering-pipeline-labs/06_kafka_streaming_ingestion`](../../data-engineering-pipeline-labs/06_kafka_streaming_ingestion).
It runs a real single-broker Kafka cluster, keyed by `site_id` for per-site
ordering, with offsets committed only after each batch is written to disk and
malformed records routed to a dead-letter topic instead of being dropped or
silently coerced.

The reasoning above held: this pipeline's bounded, scheduled workload still
gets no benefit from continuous ingestion. What changed is that the trade-off
is now backed by two working implementations instead of one implementation
and an argument. The module also surfaced a failure mode this document didn't
anticipate — a single Kafka listener cannot serve both host and container
clients, because Kafka advertises a callback address after the first
connection — which is exactly the kind of operational cost that doesn't show
up until the alternative is actually built.