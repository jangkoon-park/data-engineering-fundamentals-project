# Design Decision: Schema-on-Read vs. Schema-on-Write

## Decision Summary

**Chosen approach:** Explicit schema enforcement at transformation time (schema-on-write behavior in the transformation layer)  
**Alternative considered:** Dynamic mapping / schema-on-read (let Elasticsearch infer field types)  
**Reason:** Mapping conflict prevention, query reliability, production-grade pipeline behavior

---

## The Core Question

> When should the structure of data be defined and enforced?

Two fundamentally different philosophies exist:

1. **Schema-on-write** — structure is defined before data is stored; the system enforces it at write time
2. **Schema-on-read** — data is stored as-is; structure is interpreted when queried

The choice affects data quality, query performance, debugging complexity, and system reliability.

---

## Schema-on-Write

Schema is defined upfront. Data that doesn't conform is rejected at ingestion.

### Characteristics

| Aspect | Detail |
|---|---|
| When enforced | At write / ingestion time |
| Invalid data | Rejected — doesn't enter the system |
| Query performance | Predictable — field types are known |
| Flexibility | Lower — schema changes require migration |
| Typical systems | RDBMS, data warehouses, Avro with schema registry |

### Strengths

- **Data quality at entry:** Bad data is caught before it corrupts downstream systems
- **Consistent query behavior:** Field types are known — no runtime surprises
- **Query optimization:** Storage engines can optimize based on known types
- **Contract clarity:** Schema serves as a formal contract between producers and consumers

### Limitations

- **Rigidity:** Schema changes (adding fields, changing types) require coordination and migration
- **Upfront cost:** Schema must be designed before data arrives — not always possible with exploratory or unpredictable sources

---

## Schema-on-Read

Data is stored without enforced structure. Schema is applied when the data is queried.

### Characteristics

| Aspect | Detail |
|---|---|
| When enforced | At query / read time |
| Invalid data | Stored — errors surface later |
| Query performance | Variable — depends on how consistently data is structured |
| Flexibility | High — new fields can appear without schema changes |
| Typical systems | Data lakes (S3 + JSON), Elasticsearch with dynamic mapping, MongoDB |

### Strengths

- **Flexibility:** Ingest first, define structure later — useful for exploratory pipelines
- **No upfront schema design:** Sources can evolve without pipeline changes
- **Handles heterogeneous data:** Different documents can have different fields

### Limitations

- **Late error discovery:** A field type inconsistency surfaces at query time, not ingestion time
- **Silent failures:** In Elasticsearch, a mapping conflict can silently reject documents
- **Unpredictable queries:** Without enforced types, aggregations and filters may behave unexpectedly
- **Debugging difficulty:** Tracing a query failure back to a schema inconsistency across thousands of documents is expensive

---

## The Elasticsearch Mapping Conflict Problem

This is the specific failure mode that drives the schema decision in this project.

**How dynamic mapping works:**  
When the first document is indexed, Elasticsearch infers field types automatically.  
If `order_id` appears as an integer in the first document, it becomes `integer` in the mapping.

**What happens when a conflict arrives:**  
If a subsequent document sends `order_id` as a string, Elasticsearch rejects the document —  
or silently coerces it, depending on the field type and configuration.

In a pipeline that processes thousands of records in a batch,  
a single mapping conflict can cause silent document loss — the kind of failure that's hard to detect  
and harder to trace.

**The solution:**  
Define the index mapping explicitly before any data is indexed.  
All field types are declared. Elasticsearch enforces them. No dynamic inference.

---

## Trade-off Comparison

| Dimension | Schema-on-Write | Schema-on-Read |
|---|---|---|
| Data quality enforcement | Early — at ingestion | Late — at query time |
| Flexibility | Lower | Higher |
| Error discovery | Immediate | Delayed |
| Query reliability | High | Variable |
| Schema evolution | Requires migration | Easier |
| Best fit | Production pipelines, known data contracts | Exploratory analysis, heterogeneous sources |

---

## Decision Rationale for This Project

**Explicit schema is required for reliable serving.**  
The Elasticsearch serving layer must return consistent results.  
If field types are inferred dynamically, a single inconsistent document can corrupt the mapping  
and affect all subsequent queries on that field.

**Transformation layer enforces schema before indexing.**  
All type casting and normalization happens in the Airflow transformation stage.  
By the time data reaches Elasticsearch, every field has a known, consistent type.

**The index mapping is defined before the first document is indexed.**  
This ensures that Elasticsearch validates incoming documents against the declared schema —  
rather than inferring structure from the first document it sees.

**Schema-on-read would be acceptable for:**  
- Exploratory data analysis where flexibility matters more than consistency
- Early-stage pipelines where schema is still being discovered
- Systems where the data source is highly heterogeneous and unpredictable

> In a production pipeline, you don't discover your schema at query time.  
> You define it, enforce it, and own it.  
> This project applies that principle.
