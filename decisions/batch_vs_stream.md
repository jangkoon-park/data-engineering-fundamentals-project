# Design Decision: Batch Processing vs. Stream Processing

## Decision Summary

**Chosen approach:** Batch processing via Apache Airflow
**Alternative considered:** Stream processing (Kafka Streams, Flink, Spark Structured Streaming)
**Reason:** Deterministic execution, bounded dataset, no real-time latency requirement

---

## The Core Question

> When should data be processed — on a schedule, or as it arrives?

This is one of the most consequential decisions in pipeline design.
The wrong choice doesn't just affect performance — it affects operational complexity, failure handling, and cost.

---

## Batch Processing

Data is accumulated and processed together at scheduled intervals.

### Characteristics

| Aspect           | Detail                                               |
| ---------------- | ---------------------------------------------------- |
| Trigger          | Time-based (cron, scheduler)                         |
| Data scope       | A defined window — last hour, last day, full dataset |
| Latency          | Minutes to hours                                     |
| Execution model  | Bounded job — starts, runs, finishes                 |
| State management | Minimal — each run is largely independent            |
| Failure recovery | Re-run the job for the failed interval               |

### Strengths

* **Deterministic:** Given the same input, the same output is always produced
* **Simple failure model:** Re-run is the recovery strategy
* **Resource efficiency:** Compute is used only during scheduled windows
* **Easy to test:** Input is bounded — unit and integration tests are straightforward
* **Auditable:** Each run has a clear input set and output set

### Limitations

* **Latency:** Data is only as fresh as the last successful run
* **Late data:** Records that arrive after the processing window may be missed or require backfill
* **Large runs:** Processing large accumulated datasets requires enough compute for the peak window

---

## Stream Processing

Data is processed continuously as events arrive.

### Characteristics

| Aspect           | Detail                                                     |
| ----------------- | ----------------------------------------------------------- |
| Trigger          | Event-driven — each record triggers processing             |
| Data scope       | Unbounded — the stream has no defined end                  |
| Latency          | Milliseconds to seconds                                    |
| Execution model  | Long-running job — always on                               |
| State management | Complex — windows, watermarks, out-of-order event handling |
| Failure recovery | Checkpoint-based — requires careful design                 |

### Strengths

* **Low latency:** Results are available almost immediately after data arrives
* **Continuous output:** Downstream consumers always see the latest processed state
* **Natural fit for event data:** Logs, clickstreams, IoT, financial transactions

### Limitations

* **Complexity:** Windowing, watermarks, and out-of-order events are hard problems
* **State management:** Stateful operations (joins, aggregations over time) require durable state stores
* **Operational burden:** Long-running jobs require monitoring, checkpointing, and restart management
* **Testing difficulty:** Reproducing a specific stream state for debugging is non-trivial
* **Cost:** Compute runs continuously — not just during processing windows

---

## Trade-off Comparison

| Dimension        | Batch                                        | Stream                                                  |
| ----------------- | --------------------------------------------- | -------------------------------------------------------- |
| Latency          | Minutes to hours                             | Milliseconds to seconds                                 |
| Complexity       | Low                                          | High                                                    |
| Failure recovery | Re-run interval                              | Checkpoint replay                                       |
| Determinism      | High                                         | Harder — depends on ordering and watermarks             |
| Resource model   | Periodic burst                               | Continuous baseline                                     |
| Testing          | Straightforward                              | Difficult                                               |
| Best fit         | Reporting, scheduled pipelines, bounded data | Real-time alerts, live dashboards, event-driven systems |

---

## The Lambda Architecture Compromise

Some systems use both — batch for correctness, stream for speed.

* **Speed layer:** Stream processing for low-latency (approximate) results
* **Batch layer:** Full recomputation for accurate results
* **Serving layer:** Merges both views

**The cost:**
You're now maintaining two processing pipelines for the same data.
Any logic change must be applied in both places.
This is a significant operational burden, justified only when both low latency AND high accuracy are non-negotiable.

---

## Decision Rationale for This Project

**No real-time requirement.**
The pipeline serves scheduled reporting and structured data exploration.
Data freshness of hours — not seconds — is acceptable.

**Deterministic execution is the priority.**
Batch jobs produce the same output for the same input, every time.
This makes the pipeline easy to validate, debug, and demonstrate.

**Bounded dataset.**
The data processed in this pipeline is bounded and scheduled.
Stream processing's strengths — continuous, unbounded data handling — don't apply here.

**Operational simplicity.**
Airflow manages batch job scheduling with clear DAG definitions, retry logic, and execution history.
Replacing it with Flink or Spark Structured Streaming would add significant infrastructure complexity
with no benefit to this pipeline's actual requirements.

---

## Practical Implication in This Pipeline

In this pipeline, data is ingested as files via NiFi and processed in scheduled batches.

If stream processing had been used:

* Out-of-order handling would add unnecessary complexity without benefit
* Reprocessing failed data would require complex replay mechanisms instead of simple reruns
* Elasticsearch indexing consistency would be harder to guarantee due to partial updates

Batch processing ensures:

* full control over input boundaries
* deterministic indexing into Elasticsearch
* simple recovery via rerun without state reconstruction

---

> **Stream processing would be the right choice if:**
>
> * Results needed to be available within seconds of data arrival
> * Data was being generated continuously with no natural batch boundary
> * The system needed to respond to events in real-time (alerts, triggers, live dashboards)
>
> None of these apply here.
> Batch is not a compromise — it is the correct architectural fit.

---

## Update — Alternative Implemented for Comparison

This decision was re-examined by actually building the alternative: see
[`data-engineering-pipeline-labs/07_spark_processing`](../../data-engineering-pipeline-labs/07_spark_processing).
Rather than argue in the abstract about when a distributed engine pays off,
the module benchmarks Spark against the equivalent pandas job at four data
sizes, with outputs verified to match row-for-row before any timing is
compared.

The crossover measured on an 8-core machine sits at roughly one million rows:
below it, Spark is up to 30x slower than pandas; above it, Spark's runtime
stays close to flat while pandas scales linearly. This pipeline's batches are
well under that threshold, so the reasoning above still holds — but it now
rests on a measured number instead of a general principle about "unnecessary
infrastructure complexity."