# 1. Overview

**An Iceberg-lakehouse data-engineering lab built on the [Atlas](https://github.com/thekaveh/atlas) platform.**

Curated Spark scenarios in Scala (Zeppelin) and PySpark (Jupyter), orchestrated with Airflow, plus Maven Scala Spark apps built by Jenkins — all over Apache Iceberg on MinIO, cataloged by the Atlas Iceberg REST catalog.

---

## 1.1 Architecture

![Full-stack Lakehouse Architecture](img/overview.png)

The lab implements a **medallion lakehouse** with four layers:

```
s3a://landing/   →   bronze   →   silver   →   gold
  (raw Parquet)       (clean)     (enriched)   (aggregated/modelled)
```

Every table is an **Apache Iceberg** table, accessed through the Atlas **Iceberg REST catalog** (`lakehouse`). Compute is provided by a Spark cluster; Trino handles ad-hoc SQL and federated queries. Redpanda (Kafka-compatible) backs the event-ingest, windowing, and CDC streaming scenarios. `streaming_ingest-gh_archive-spark-iceberg` uses an incremental file source and requires no Kafka broker. Airflow schedules production DAGs; Jenkins builds and publishes Maven Spark apps to MinIO artifacts.

---

## 1.2 Quick navigation

<div class="grid cards" markdown>

-   :material-database-search:{ .lg .middle } **Scenario catalog**

    ---

    19 end-to-end Spark and Trino scenarios across bronze, silver, and gold layers.

     [:octicons-arrow-right-24: Browse scenarios](Scenarios.md)

-   :material-rocket-launch:{ .lg .middle } **Spark apps**

    ---

    2 CI-verified Maven Scala Spark apps built by Jenkins and run by Airflow.

     [:octicons-arrow-right-24: Browse apps](Spark-Apps.md)

-   :material-table-large:{ .lg .middle } **Datasets**

    ---

    5 curated datasets (NYC Taxi, TPC-H, Online Retail, GH Archive, Events) with `make datasets`.

    [:octicons-arrow-right-24: Dataset guide](Datasets.md)

-   :material-layers-triple:{ .lg .middle } **Lakehouse design**

    ---

    Medallion layout, Iceberg namespaces, MinIO buckets, and the bronze smoke test.

    [:octicons-arrow-right-24: Lakehouse guide](Lakehouse.md)

-   :material-check-decagram:{ .lg .middle } **Atlas platform**

    ---

    A1–A9 Atlas enablement checklist, expectations, and go-live runbook.

    [:octicons-arrow-right-24: Atlas enablement](Atlas-Enablement.md)

-   :material-play-box-multiple:{ .lg .middle } **Getting started**

    ---

    Prerequisites, `make datasets`, starting the stack, and running notebooks.

    [:octicons-arrow-right-24: Quick start](Getting-Started.md)

</div>

---

## 1.3 By the numbers

| What | Count |
|------|-------|
| Scenario notebooks (Scala + PySpark pairs) | 19 (14 batch, 4 streaming, 1 hybrid) |
| CI-verified Maven Spark apps | 2 |
| Curated datasets | 5 |
| Atlas enablement items (A1–A9) | 9 |
| Iceberg medallion layers | 3 (bronze / silver / gold) |

---

## 1.4 Scenario catalog

| Scenario | Engine | Layer | Dataset |
|---|---|---|---|
| [batch_ingest-nyc_taxi-spark-iceberg](Batch-Ingest-Nyc-Taxi-Spark-Iceberg.md) | Spark | Bronze | NYC Taxi |
| [medallion-nyc_taxi-spark-iceberg](Medallion-Nyc-Taxi-Spark-Iceberg.md) | Spark | Bronze→Silver→Gold | NYC Taxi |
| [data_quality-nyc_taxi-spark-iceberg](Data-Quality-Nyc-Taxi-Spark-Iceberg.md) | Spark | Silver | NYC Taxi |
| [schema_evolution-gh_archive-spark-iceberg](Schema-Evolution-Gh-Archive-Spark-Iceberg.md) | Spark | Silver | GH Archive |
| [time_travel-nyc_taxi-spark-iceberg](Time-Travel-Nyc-Taxi-Spark-Iceberg.md) | Spark | Silver | NYC Taxi |
| [table_maintenance-nyc_taxi-spark-iceberg](Table-Maintenance-Nyc-Taxi-Spark-Iceberg.md) | Spark | Silver | NYC Taxi |
| [streaming_ingest-events-spark-iceberg](Streaming-Ingest-Events-Spark-Iceberg.md) | Spark (stream) | Bronze | Events |
| [streaming_ingest-gh_archive-spark-iceberg](Streaming-Ingest-Gh-Archive-Spark-Iceberg.md) | Spark (stream) | Bronze | GH Archive |
| [streaming_windows-events-spark-iceberg](Streaming-Windows-Events-Spark-Iceberg.md) | Spark (stream) | Silver | Events |
| [cdc_streaming-online_retail-spark-iceberg](Cdc-Streaming-Online-Retail-Spark-Iceberg.md) | Spark (stream) | Silver | Online Retail |
| [federated_query-nyc_taxi-trino-iceberg](Federated-Query-Nyc-Taxi-Trino-Iceberg.md) | Trino | Gold | NYC Taxi |
| [bi_query-tpch-trino-iceberg](Bi-Query-Tpch-Trino-Iceberg.md) | Trino | Gold | TPC-H |
| [join_optimization-tpch-spark-iceberg](Join-Optimization-Tpch-Spark-Iceberg.md) | Spark | Gold | TPC-H |
| [star_schema-tpch-spark-iceberg](Star-Schema-Tpch-Spark-Iceberg.md) | Spark | Gold | TPC-H |
| [feature_engineering-movielens-spark-iceberg](Feature-Engineering-Movielens-Spark-Iceberg.md) | Spark | Gold | MovieLens |
| [scd2-online_retail-spark-iceberg](Scd2-Online-Retail-Spark-Iceberg.md) | Spark | Silver | Online Retail |
| [json_flatten-gh_archive-spark-iceberg](Json-Flatten-Gh-Archive-Spark-Iceberg.md) | Spark | Silver | GH Archive |
| [sessionization-gh_archive-spark-iceberg](Sessionization-Gh-Archive-Spark-Iceberg.md) | Spark | Silver | GH Archive |
| [incremental_upsert-online_retail-spark-iceberg](Incremental-Upsert-Online-Retail-Spark-Iceberg.md) | Spark | Silver | Online Retail |

---

## 1.5 Scenarios by Category

**Batch Ingestion** — `batch_ingest`

**Medallion Pipeline** — `medallion`

**Data Quality** — `data_quality`

**Schema & Maintenance** — `schema_evolution`, `time_travel`, `table_maintenance`

**Streaming** — `streaming_ingest` (events + gh_archive), `streaming_windows`, `cdc_streaming`

**BI & Queries** — `federated_query`, `bi_query`

**Join Optimization** — `join_optimization`

**Dimensional Modeling** — `star_schema`

**Feature Engineering** — `feature_engineering`

**SCD** — `scd2`

**JSON Processing** — `json_flatten`

**Session Analysis** — `sessionization`

---

!!! tip "New here?"
    Start with [Getting started](Getting-Started.md) to get the stack running, then pick a scenario from the [catalog](Scenarios.md) or dive into the [lakehouse design](Lakehouse.md).

!!! info "Atlas platform"
    The Atlas platform underpins this lab. See [Atlas enablement](Atlas-Enablement.md) for the full A1–A9 checklist and [Go-live runbook](Atlas-Go-Live-Runbook.md) for production readiness steps.
