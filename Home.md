# data-eng-lab

![data-eng-lab architecture poster](img/overview.png)

**An Iceberg-lakehouse data-engineering lab built on the [Atlas](https://github.com/thekaveh/atlas) platform.**

`data-eng-lab` consumes Atlas as its pinned `infra/` git submodule through `atlas.consumer.yml`, so `make up` launches the default development profile as the **Data Engineering** workspace. It pairs 19 Zeppelin and Jupyter scenario notebooks—17 Scala/PySpark implementations plus two Trino client pairs—with Iceberg on MinIO, Airflow, Jenkins-built Spark apps, Trino, and Redpanda for three broker-backed streams.

| Area | Technology |
|---|---|
| Platform | Atlas · Docker Compose · consumer manifest overrides |
| Compute and notebooks | Apache Spark · Jupyter · Zeppelin |
| Lakehouse and storage | Apache Iceberg · Iceberg REST · MinIO |
| Orchestration and delivery | Apache Airflow · Jenkins · Maven |
| Query and streaming | Trino · Redpanda · Spark Structured Streaming |

## 1. Quick start

```bash
git submodule update --init --recursive infra
uv sync --all-groups
make up
make datasets
make verify
```

The launcher validates `atlas.consumer.yml`, materializes the Atlas environment, starts the data-engineering track, registers the Iceberg namespaces, and runs the repository preflight. See [Getting started](Getting-Started.md) for prerequisites, endpoints, and the complete walkthrough.

## 2. Architecture

The landing zone and the three Iceberg medallion layers are distinct storage stages:

```text
s3a://landing/  →  bronze  →  silver  →  gold
raw source data    clean      enriched    aggregated/modelled
```

Every curated table is an Apache Iceberg table accessed through the Atlas Iceberg REST catalog (`lakehouse`). Spark supplies compute, Trino handles ad-hoc and federated SQL, and Airflow schedules production DAGs. Jenkins builds Maven Scala Spark apps and publishes their JARs to MinIO. Redpanda (Kafka-compatible) backs the event-ingest, windowing, and CDC streaming scenarios. `streaming_ingest-gh_archive-spark-iceberg` uses an incremental file source and requires no Kafka broker.

## 3. Explore the lab

| Destination | What it contains |
|---|---|
| [Scenario catalog](Scenarios.md) | All 19 end-to-end scenarios, dependencies, execution modes, and source datasets |
| [Notebook walkthroughs](Notebooks.md) | Side-by-side docs for 17 Scala/PySpark pairs and two Trino SQL/client pairs |
| [Spark apps](Spark-Apps.md) | Two CI-built Maven applications published by Jenkins and submitted through Airflow |
| [Datasets](Datasets.md) | NYC Taxi, TPC-H, Online Retail, GH Archive, and MovieLens data plus synthetic events |
| [Lakehouse design](Lakehouse.md) | Landing, bronze, silver, gold, namespaces, buckets, and catalog behavior |
| [Atlas enablement](Atlas-Enablement.md) | Accepted consumer configuration and the A1–A9 infrastructure record |
| [Go-live runbook](Atlas-Go-Live-Runbook.md) | Reproducible platform, notebook, DAG, and Spark-application acceptance |

## 4. Scenario catalog

| Scenario | Engine | Layer | Dataset/source |
|---|---|---|---|
| [batch_ingest-nyc_taxi-spark-iceberg](Batch-Ingest-Nyc-Taxi-Spark-Iceberg.md) | Spark | Bronze | NYC Taxi |
| [medallion-nyc_taxi-spark-iceberg](Medallion-Nyc-Taxi-Spark-Iceberg.md) | Spark | Bronze → Silver → Gold | NYC Taxi |
| [data_quality-nyc_taxi-spark-iceberg](Data-Quality-Nyc-Taxi-Spark-Iceberg.md) | Spark | Silver | NYC Taxi |
| [schema_evolution-gh_archive-spark-iceberg](Schema-Evolution-Gh-Archive-Spark-Iceberg.md) | Spark | Silver | GH Archive |
| [time_travel-nyc_taxi-spark-iceberg](Time-Travel-Nyc-Taxi-Spark-Iceberg.md) | Spark | Silver | NYC Taxi |
| [table_maintenance-nyc_taxi-spark-iceberg](Table-Maintenance-Nyc-Taxi-Spark-Iceberg.md) | Spark | Silver | NYC Taxi |
| [streaming_ingest-events-spark-iceberg](Streaming-Ingest-Events-Spark-Iceberg.md) | Spark stream | Bronze | Redpanda events |
| [streaming_ingest-gh_archive-spark-iceberg](Streaming-Ingest-Gh-Archive-Spark-Iceberg.md) | Spark stream | Bronze | GH Archive files |
| [streaming_windows-events-spark-iceberg](Streaming-Windows-Events-Spark-Iceberg.md) | Spark stream | Silver | Redpanda events |
| [cdc_streaming-online_retail-spark-iceberg](Cdc-Streaming-Online-Retail-Spark-Iceberg.md) | Spark stream | Silver | Redpanda CDC |
| [federated_query-nyc_taxi-trino-iceberg](Federated-Query-Nyc-Taxi-Trino-Iceberg.md) | Trino | Gold | NYC Taxi |
| [bi_query-tpch-trino-iceberg](Bi-Query-Tpch-Trino-Iceberg.md) | Trino | Gold | TPC-H |
| [join_optimization-tpch-spark-iceberg](Join-Optimization-Tpch-Spark-Iceberg.md) | Spark | Gold | TPC-H |
| [star_schema-tpch-spark-iceberg](Star-Schema-Tpch-Spark-Iceberg.md) | Spark | Gold | TPC-H |
| [feature_engineering-movielens-spark-iceberg](Feature-Engineering-Movielens-Spark-Iceberg.md) | Spark | Gold | MovieLens |
| [scd2-online_retail-spark-iceberg](Scd2-Online-Retail-Spark-Iceberg.md) | Spark | Silver | Online Retail |
| [json_flatten-gh_archive-spark-iceberg](Json-Flatten-Gh-Archive-Spark-Iceberg.md) | Spark | Silver | GH Archive |
| [sessionization-gh_archive-spark-iceberg](Sessionization-Gh-Archive-Spark-Iceberg.md) | Spark | Silver | GH Archive |
| [incremental_upsert-online_retail-spark-iceberg](Incremental-Upsert-Online-Retail-Spark-Iceberg.md) | Spark | Silver | Online Retail |

## 5. By the numbers

| Inventory | Count |
|---|---:|
| Paired Zeppelin and Jupyter scenario implementations | 19 |
| Dual-language Scala/PySpark parity pairs | 17 |
| Redpanda-backed Structured Streaming scenarios | 3 |
| Incremental file-source Structured Streaming scenarios | 1 |
| CI-built Maven Spark apps | 2 |
| Curated downloaded datasets | 5 |
| Iceberg medallion layers | 3 |

> New here? Run the [Getting started](Getting-Started.md) walkthrough, then choose a scenario from the [catalog](Scenarios.md).
