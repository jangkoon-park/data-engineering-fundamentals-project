# Data Engineering Fundamentals Project

## Overview

This project is a structured study of core data engineering concepts,
with a focus on **translating theory into practical system design decisions**.

Rather than summarizing a book, this repository captures:

* key concepts in data engineering
* trade-offs between architectural choices
* how those decisions are applied to real pipeline systems

---

## Purpose

The goal of this project is not to learn tools in isolation, but to understand:

> how data systems are designed
> and why certain architectural decisions are made

This includes:

* ingestion strategies
* storage design
* transformation approaches
* serving patterns

---

## Structure

```text
data-engineering-fundamentals-project/
├── README.md
├── concepts/
│   ├── ingestion.md
│   ├── storage.md
│   ├── transformation.md
│   └── serving.md
├── decisions/
│   ├── file_vs_kafka.md
│   ├── batch_vs_stream.md
│   └── schema_design.md
├── mapping_to_pipeline/
│   └── pipeline_mapping.md
└── key_concepts.md
```

---

## Key Concepts

This repository covers the core layers of data engineering systems:

* **Data Generation & Ingestion**
* **Storage Systems**
* **Data Transformation**
* **Serving & Query Layer**

Each concept is documented with a focus on:

* system role
* common patterns
* real-world implications

---

## Design Decisions

A central part of this project is understanding **trade-offs**.

Examples include:

* File-based pipeline vs message-based pipeline (Kafka)
* Batch processing vs streaming processing
* Schema-on-read vs schema-on-write

Each decision is documented with:

* context
* advantages / disadvantages
* when to use each approach

---

## Mapping to Real Pipeline

The concepts and decisions in this project are applied to a real pipeline system:

```text
NiFi → ingestion layer  
Airflow → batch processing layer  
Elasticsearch → serving layer
```

### Key Design Choices

* File-based transfer instead of Kafka
  → simplifies reproducibility and isolates system boundaries

* Batch processing instead of streaming
  → ensures deterministic execution in a local environment

* Explicit schema normalization in processing layer
  → ensures compatibility between ingestion and serving

---

## Key Concepts Summary

The file `key_concepts.md` includes essential topics such as:

* Change Data Capture (CDC)
* Message queues and event streaming
* Data consistency and duplication issues
* System boundaries and failure points

---

## Key Takeaway

This project is not about memorizing concepts.

It is about:

> understanding how data systems are designed
> and how theoretical concepts translate into practical architecture

---

## 한국어 요약

이 프로젝트는 데이터 엔지니어링 핵심 개념을 정리하는 것이 아니라,
**개념을 실제 설계 판단으로 연결하는 것을 목표로 합니다.**

* 데이터 수집, 저장, 변환, 서빙 전 계층 개념 정리
* 파일 vs Kafka, 배치 vs 스트리밍 등 설계 선택 비교
* 실제 파이프라인(NiFi → Airflow → Elasticsearch)에 적용

핵심은 “무엇을 배웠는가”가 아니라
**“왜 그렇게 설계했는가”입니다.**
