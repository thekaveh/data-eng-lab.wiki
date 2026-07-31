# 6.1. Index

Each scenario ships paired Zeppelin (Scala) and Jupyter (PySpark) notebooks with identical logic.
The manifest-owned walkthroughs below are the canonical notebook documentation; each shows the section map, the side-by-side Scala/PySpark walkthrough for every numbered section, and the parity statement.

Update a walkthrough alongside its source notebooks, then run `make docs-check`. The aggregate gate verifies that every paired scenario has exactly one manifest-owned walkthrough and projects it to the site and wiki.

## Batch

- [batch_ingest-nyc_taxi-spark-iceberg](Notebook-Batch-Ingest-Nyc-Taxi-Spark-Iceberg.md)
- [medallion-nyc_taxi-spark-iceberg](Notebook-Medallion-Nyc-Taxi-Spark-Iceberg.md)

## Streaming

- [streaming_ingest-events-spark-iceberg](Notebook-Streaming-Ingest-Events-Spark-Iceberg.md)
- [streaming_ingest-gh_archive-spark-iceberg](Notebook-Streaming-Ingest-Gh-Archive-Spark-Iceberg.md)
- [streaming_windows-events-spark-iceberg](Notebook-Streaming-Windows-Events-Spark-Iceberg.md)
- [cdc_streaming-online_retail-spark-iceberg](Notebook-Cdc-Streaming-Online-Retail-Spark-Iceberg.md)

## Quality / Modeling

- [data_quality-nyc_taxi-spark-iceberg](Notebook-Data-Quality-Nyc-Taxi-Spark-Iceberg.md)
- [schema_evolution-gh_archive-spark-iceberg](Notebook-Schema-Evolution-Gh-Archive-Spark-Iceberg.md)
- [star_schema-tpch-spark-iceberg](Notebook-Star-Schema-Tpch-Spark-Iceberg.md)
- [feature_engineering-movielens-spark-iceberg](Notebook-Feature-Engineering-Movielens-Spark-Iceberg.md)
- [scd2-online_retail-spark-iceberg](Notebook-Scd2-Online-Retail-Spark-Iceberg.md)

## Ops

- [time_travel-nyc_taxi-spark-iceberg](Notebook-Time-Travel-Nyc-Taxi-Spark-Iceberg.md)
- [table_maintenance-nyc_taxi-spark-iceberg](Notebook-Table-Maintenance-Nyc-Taxi-Spark-Iceberg.md)
- [incremental_upsert-online_retail-spark-iceberg](Notebook-Incremental-Upsert-Online-Retail-Spark-Iceberg.md)

## SQL / Analytics

- [bi_query-tpch-trino-iceberg](Notebook-Bi-Query-Tpch-Trino-Iceberg.md)
- [federated_query-nyc_taxi-trino-iceberg](Notebook-Federated-Query-Nyc-Taxi-Trino-Iceberg.md)
- [join_optimization-tpch-spark-iceberg](Notebook-Join-Optimization-Tpch-Spark-Iceberg.md)

## Semi-structured

- [json_flatten-gh_archive-spark-iceberg](Notebook-Json-Flatten-Gh-Archive-Spark-Iceberg.md)
- [sessionization-gh_archive-spark-iceberg](Notebook-Sessionization-Gh-Archive-Spark-Iceberg.md)

## See Also

- [Scenario Catalog](Scenarios.md)
- [Spark Apps](Spark-Apps.md)
