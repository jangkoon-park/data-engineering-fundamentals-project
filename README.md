# Data Engineering Fundamentals Project

## Overview

This project demonstrates how I design real-world data pipelines
with a focus on **architectural trade-offs, system boundaries, and reliability**.

This project reflects how I approach production pipeline design —
prioritizing reliability, reproducibility, and system isolation.

Rather than summarizing theory, this repository shows:

- how data systems are structured end-to-end
- how design decisions are made — and why
- how those decisions impact pipeline reliability and maintainability

---

## What This Project Demonstrates

- Designed and documented a batch pipeline: **NiFi → Airflow → Elasticsearch**
- Evaluated file-based vs. Kafka architecture and documented the trade-off with clear rationale
- Enforced explicit schema normalization before serving to prevent Elasticsearch mapping conflicts
- Structured each layer with clear boundaries to enable independent failure recovery
- Applied idempotent transformation design to ensure safe pipeline reruns

---

## Example Scenario

Designed a batch pipeline for structured data ingestion
where **consistency, reproducibility, and failure isolation**
were more critical than real-time processing.

---

## Purpose

The goal is not to learn tools in isolation, but to demonstrate:

> how data systems are designed  
> and why certain architectural decisions are made over alternatives

This includes:

- ingestion strategies
- storage design
- transformation approaches
- serving patterns

---

## Pipeline

```text
[Source Data]
      │
      ▼
┌─────────────┐
│  Apache     │  ← Ingestion Layer
│  NiFi       │     file-based, bounded, reproducible
└─────────────┘
      │
      ▼
┌─────────────┐
│  Apache     │  ← Transformation Layer
│  Airflow    │     batch, schema normalization, idempotent
└─────────────┘
      │
      ▼
┌─────────────┐
│Elasticsearch│  ← Serving Layer
└─────────────┘     explicit mapping, index-based retrieval
```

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

## Key Design Decisions

| Decision | Chosen | Alternative | Reason |
|---|---|---|---|
| Data transport | File-based (NiFi) | Kafka | No real-time requirement; reproducibility and simplicity prioritized |
| Processing model | Batch (Airflow) | Stream (Flink / Spark Streaming) | Bounded dataset; deterministic execution required |
| Schema enforcement | Explicit mapping | Elasticsearch dynamic mapping | Prevent silent mapping conflicts and document rejection |

Each decision is documented in [`decisions/`](./decisions/) with full trade-off analysis.

---

## Concepts Covered

| Layer | Topics |
|---|---|
| Ingestion | Batch vs. streaming ingestion, CDC, push vs. pull, file vs. event-based |
| Storage | Object storage, OLTP vs. OLAP, schema-on-read vs. schema-on-write, file formats |
| Transformation | Structural transformation, cleaning, business logic, idempotency, batch vs. incremental |
| Serving | Query patterns, pre-aggregation, consistency and freshness, search index serving |

Full concept documentation in [`concepts/`](./concepts/).  
Foundational reference terms in [`key_concepts.md`](./key_concepts.md).

---

## Key Takeaway

This project is not about memorizing concepts or listing tools.  
It is about:

> understanding how data systems are designed  
> and demonstrating that architectural decisions can be made — and defended

Every design choice in this pipeline has a documented reason.  
Every alternative was considered before being rejected.

---

## Update — Alternatives Were Later Built

The rejected options in the table above were subsequently implemented and measured:
[`data-engineering-pipeline-labs/06_kafka_streaming_ingestion`](https://github.com/jangkoon-park/data-engineering-pipeline-labs)
and `07_spark_processing`. The original reasoning held, but it now rests on two
working implementations rather than one implementation and an argument. See the
Update sections in [`decisions/file_vs_kafka.md`](./decisions/file_vs_kafka.md)
and [`decisions/batch_vs_stream.md`](./decisions/batch_vs_stream.md).

---

## 한국어 요약

데이터 파이프라인을 **어떻게 설계했는가**가 아니라 **왜 그렇게 설계했는가**를 기록한 저장소입니다. 도구 사용법이나 개념 정리가 아니라, 선택지를 비교하고 하나를 고른 근거를 남기는 것이 목적입니다.

### 다루는 것

```
[Source] → NiFi (수집) → Airflow (변환) → Elasticsearch (서빙)
           파일 기반      배치·멱등        명시적 매핑
```

각 계층을 왜 그렇게 나눴는지, 계층 사이 경계를 어디에 그었는지, 그리고 그 경계가 장애 격리에 어떻게 작용하는지를 문서로 남겼습니다.

### 세 가지 설계 판단

| 항목 | 선택 | 기각한 대안 | 이유 |
|---|---|---|---|
| 데이터 전송 | 파일 기반 (NiFi) | Kafka | 실시간 요구 없음. 재현성과 단순성 우선 |
| 처리 모델 | 배치 (Airflow) | 스트림 (Flink/Spark Streaming) | 유한한 데이터셋. 결정적 실행 필요 |
| 스키마 적용 | 명시적 매핑 | Elasticsearch 동적 매핑 | 매핑 충돌로 인한 문서 유실 방지 |

세 번째 항목이 특히 중요합니다. Elasticsearch의 동적 매핑은 첫 문서를 보고 필드 타입을 추론하는데, 이후 다른 타입의 문서가 오면 **거부하거나 조용히 형변환합니다.** 수천 건 배치에서 단 한 건의 매핑 충돌이 문서 유실을 일으키고, 그건 탐지도 추적도 어렵습니다. 그래서 첫 문서가 들어가기 전에 매핑을 확정합니다.

### 기각한 대안을 나중에 실제로 만들었습니다

이 저장소의 판단은 문서로 끝나지 않았습니다. Kafka와 Spark를 [`data-engineering-pipeline-labs`](https://github.com/jangkoon-park/data-engineering-pipeline-labs)의 06·07번 모듈로 **직접 구현하고 측정**했습니다.

- Kafka: 단일 브로커 실행, 1,000건 중 996건 정상 처리 + 4건 DLQ, 유실 0건 검증
- Spark: pandas 대비 교차점이 **약 100만 행**임을 실측 (그 아래에서는 Spark가 최대 30배 느림)

원래 판단은 유지됐지만, 이제 그 판단이 **"구현 대 의견"이 아니라 "구현 대 구현"**의 비교 위에 서 있습니다. 각 결정 문서 하단의 Update 섹션에 그 내용을 반영해 두었습니다.

### 핵심

이 저장소는 개념을 외웠다는 증명이 아닙니다.

> 아키텍처 결정을 내릴 수 있고, 그 결정을 **방어할 수 있다**는 것

모든 선택에는 기록된 이유가 있고, 모든 대안은 기각되기 전에 검토됐습니다. 그리고 그중 둘은 나중에 실제로 만들어져서, 기각이 옳았는지까지 확인됐습니다.
