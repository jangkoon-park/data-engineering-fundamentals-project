# Data Transformation

## What This Layer Does

Transformation converts raw data into a form that downstream systems can use reliably.  
This includes cleaning, normalizing, joining, aggregating, and enforcing schema.

> Transformation is where business logic lives.  
> Everything upstream delivers raw material. Everything downstream consumes structured output.

---

## Why Transformation Is a Dedicated Layer

A common anti-pattern is embedding transformation inside ingestion or serving.

**The problem:**
- Ingestion-time transformation tightly couples extraction logic with business rules
- Serving-time transformation means every query recomputes the same logic
- Both approaches make pipelines harder to test, debug, and reuse

**The principle:**  
Transformation should be an explicit, isolated stage.  
Raw data in. Clean, structured data out.

---

## Transformation Types

### Structural Transformation

Changes the shape of data without applying business logic.

| Operation | Example |
|---|---|
| Type casting | String `"2024-01-15"` → Date |
| Field renaming | `cust_id` → `customer_id` |
| Flattening | Nested JSON → flat columns |
| Pivoting | Rows to columns |

These are prerequisites for any downstream processing.  
They should be deterministic and idempotent.

---

### Cleaning and Validation

Handles data quality issues before they reach downstream consumers.

| Issue | Approach |
|---|---|
| Null values | Drop, fill with default, or flag |
| Duplicates | Deduplicate by key + timestamp |
| Out-of-range values | Filter or quarantine |
| Encoding issues | Normalize to UTF-8 |

**Key principle:**  
Bad data caught early is cheap. Bad data that reaches a dashboard or model is expensive.  
Validation at transformation time is the right place to enforce quality contracts.

---

### Business Logic Transformation

Applies domain rules to produce meaningful output.

| Operation | Example |
|---|---|
| Aggregation | Daily revenue by region |
| Joining | Orders + customers → enriched order records |
| Derived fields | `profit = revenue - cost` |
| Categorization | Map raw status codes to business labels |

This is the most critical category — and the most likely to change.  
Keeping business logic in the transformation layer (not in SQL views or application code) makes it auditable and testable.

---

## Batch vs. Incremental Transformation

### Full Recomputation (Batch)

Re-processes the entire dataset on each run.

| Aspect | Characteristic |
|---|---|
| Simplicity | High — no state management required |
| Correctness | Easy to guarantee |
| Cost | Increases with data volume |
| Best fit | Small-to-medium datasets, daily pipelines |

### Incremental Processing

Processes only new or changed records since the last run.

| Aspect | Characteristic |
|---|---|
| Efficiency | High — processes less data per run |
| Complexity | Higher — requires watermarks or change tracking |
| Risk | Late-arriving data can be missed without careful design |
| Best fit | Large datasets, frequent pipeline runs |

**Decision in this project:**  
Full batch recomputation is used intentionally.  
The dataset is bounded, the pipeline runs on a schedule, and deterministic output is the priority.  
Incremental processing would add complexity without a proportional benefit here.

---

## Idempotency: A Non-Negotiable Property

A transformation is idempotent if running it multiple times produces the same result.

**Why it matters:**  
Pipelines fail. When they do, you need to re-run safely without producing duplicates or corrupted state.

**How to enforce it:**
- Write outputs to a new partition or file — don't append to existing
- Use `INSERT OVERWRITE` or equivalent — not `INSERT INTO`
- Key deduplication on natural business keys, not pipeline-generated IDs

---

## Applied to This Project

| Component | Role |
|---|---|
| Apache Airflow | Orchestrates transformation jobs on a batch schedule |
| Transformation logic | Python-based processing — type casting, normalization, schema enforcement |
| Input | Raw files from NiFi ingestion layer |
| Output | Schema-normalized files ready for Elasticsearch indexing |

**Key design choice — explicit schema normalization:**  
Rather than relying on Elasticsearch's dynamic mapping to infer field types,  
all fields are explicitly typed before indexing.

This prevents mapping conflicts (a common failure mode in Elasticsearch pipelines)  
and ensures consistent query behavior across index updates.

> Dynamic mapping is convenient for exploration.  
> Explicit schema is required for production reliability.
