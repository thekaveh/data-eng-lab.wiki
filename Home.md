<!-- AUTO-GENERATED — do not edit; run scripts/build_docs.py -->
# data-eng-lab

**An Iceberg-lakehouse data-engineering lab built on the [Atlas](https://github.com/thekaveh/atlas) platform.**

Curated Spark scenarios in Scala (Zeppelin) and PySpark (Jupyter), orchestrated with Airflow, plus Maven Scala Spark apps built by Jenkins — all over Apache Iceberg on MinIO, cataloged by the Atlas Iceberg REST catalog.

---

## 1.1 Architecture

![Full-stack Lakehouse Architecture](overview.svg)

The lab implements a **medallion lakehouse** with four layers:

```
s3a://landing/   →   bronze   →   silver   →   gold
  (raw Parquet)       (clean)     (enriched)   (aggregated/modelled)
```

Every table is an **Apache Iceberg** table, accessed through the Atlas **Iceberg REST catalog** (`lakehouse`). Compute is provided by a Spark cluster; Trino handles ad-hoc SQL and federated queries. Redpanda (Kafka-compatible) drives all streaming scenarios. Airflow schedules production DAGs; Jenkins builds and publishes Maven Spark apps to MinIO artifacts.

---

## 1.2 Quick navigation

<div class="grid cards" markdown>

-   :material-database-search:{ .lg .middle } **Scenario catalog**

    ---

    19 end-to-end Spark and Trino scenarios across bronze, silver, and gold layers.

     [[Scenario-index]]

-   :material-rocket-launch:{ .lg .middle } **Spark apps**

    ---

    2 CI-verified Maven Scala Spark apps built by Jenkins and run by Airflow.

     [[App-index]]

-   :material-table-large:{ .lg .middle } **Datasets**

    ---

    5 curated datasets (NYC Taxi, TPC-H, Online Retail, GH Archive, Events) with `make datasets`.

    [[Datasets]]

-   :material-layers-triple:{ .lg .middle } **Lakehouse design**

    ---

    Medallion layout, Iceberg namespaces, MinIO buckets, and the bronze smoke test.

    [[Lakehouse]]

-   :material-check-decagram:{ .lg .middle } **Atlas platform**

    ---

    A1–A9 Atlas enablement checklist, expectations, and go-live runbook.

    :octicons-arrow-right-24: Atlas enablement

-   :material-play-box-multiple:{ .lg .middle } **Getting started**

    ---

    Prerequisites, `make datasets`, starting the stack, and running notebooks.

    [[Getting-Started]]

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
| [[Scenario-batch_ingest-nyc_taxi-spark-iceberg]] | Spark | Bronze | NYC Taxi |
| [[Scenario-medallion-nyc_taxi-spark-iceberg]] | Spark | Bronze→Silver→Gold | NYC Taxi |
| [[Scenario-data_quality-nyc_taxi-spark-iceberg]] | Spark | Silver | NYC Taxi |
| [[Scenario-schema_evolution-gh_archive-spark-iceberg]] | Spark | Silver | GH Archive |
| [[Scenario-time_travel-nyc_taxi-spark-iceberg]] | Spark | Silver | NYC Taxi |
| [[Scenario-table_maintenance-nyc_taxi-spark-iceberg]] | Spark | Silver | NYC Taxi |
| [[Scenario-streaming_ingest-events-spark-iceberg]] | Spark (stream) | Bronze | Events |
| [[Scenario-streaming_ingest-gh_archive-spark-iceberg]] | Spark (stream) | Bronze | GH Archive |
| [[Scenario-streaming_windows-events-spark-iceberg]] | Spark (stream) | Silver | Events |
| [[Scenario-cdc_streaming-online_retail-spark-iceberg]] | Spark (stream) | Silver | Online Retail |
| [[Scenario-federated_query-nyc_taxi-trino-iceberg]] | Trino | Gold | NYC Taxi |
| [[Scenario-bi_query-tpch-trino-iceberg]] | Trino | Gold | TPC-H |
| [[Scenario-join_optimization-tpch-spark-iceberg]] | Spark | Gold | TPC-H |
| [[Scenario-star_schema-tpch-spark-iceberg]] | Spark | Gold | TPC-H |
| [[Scenario-feature_engineering-movielens-spark-iceberg]] | Spark | Gold | MovieLens |
| [[Scenario-scd2-online_retail-spark-iceberg]] | Spark | Silver | Online Retail |
| [[Scenario-json_flatten-gh_archive-spark-iceberg]] | Spark | Silver | GH Archive |
| [[Scenario-sessionization-gh_archive-spark-iceberg]] | Spark | Silver | GH Archive |
| [[Scenario-incremental_upsert-online_retail-spark-iceberg]] | Spark | Silver | Online Retail |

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
    Start with [[Getting-Started]] to get the stack running, then pick a scenario from the [[Scenario-index]] or dive into the [[Lakehouse]].

!!! info "Atlas platform"
    The Atlas platform underpins this lab. See Atlas enablement for the full A1–A9 checklist and Go-live runbook for production readiness steps.

## Scenarios

- [[Scenario-batch_ingest-nyc_taxi-spark-iceberg|batch_ingest-nyc_taxi-spark-iceberg]]
- [[Scenario-bi_query-tpch-trino-iceberg|bi_query-tpch-trino-iceberg]]
- [[Scenario-cdc_streaming-online_retail-spark-iceberg|cdc_streaming-online_retail-spark-iceberg]]
- [[Scenario-data_quality-nyc_taxi-spark-iceberg|data_quality-nyc_taxi-spark-iceberg]]
- [[Scenario-feature_engineering-movielens-spark-iceberg|feature_engineering-movielens-spark-iceberg]]
- [[Scenario-federated_query-nyc_taxi-trino-iceberg|federated_query-nyc_taxi-trino-iceberg]]
- [[Scenario-incremental_upsert-online_retail-spark-iceberg|incremental_upsert-online_retail-spark-iceberg]]
- [[Scenario-join_optimization-tpch-spark-iceberg|join_optimization-tpch-spark-iceberg]]
- [[Scenario-json_flatten-gh_archive-spark-iceberg|json_flatten-gh_archive-spark-iceberg]]
- [[Scenario-medallion-nyc_taxi-spark-iceberg|medallion-nyc_taxi-spark-iceberg]]
- [[Scenario-scd2-online_retail-spark-iceberg|scd2-online_retail-spark-iceberg]]
- [[Scenario-schema_evolution-gh_archive-spark-iceberg|schema_evolution-gh_archive-spark-iceberg]]
- [[Scenario-sessionization-gh_archive-spark-iceberg|sessionization-gh_archive-spark-iceberg]]
- [[Scenario-star_schema-tpch-spark-iceberg|star_schema-tpch-spark-iceberg]]
- [[Scenario-streaming_ingest-events-spark-iceberg|streaming_ingest-events-spark-iceberg]]
- [[Scenario-streaming_ingest-gh_archive-spark-iceberg|streaming_ingest-gh_archive-spark-iceberg]]
- [[Scenario-streaming_windows-events-spark-iceberg|streaming_windows-events-spark-iceberg]]
- [[Scenario-table_maintenance-nyc_taxi-spark-iceberg|table_maintenance-nyc_taxi-spark-iceberg]]
- [[Scenario-time_travel-nyc_taxi-spark-iceberg|time_travel-nyc_taxi-spark-iceberg]]

## Spark Apps

- [[App-nyc-taxi-etl|NYC Taxi ETL — Raw to Bronze]]
- [[App-nyc-taxi-medallion|NYC Taxi Medallion Pipeline]]
