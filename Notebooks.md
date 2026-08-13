# 6.1. Index

Each scenario ships paired Zeppelin and Jupyter notebooks with equivalent intent. Seventeen Spark scenarios pair Scala with PySpark; the two Trino scenarios pair `%trino` SQL with the Python Trino client.
The manifest-owned walkthroughs below are canonical. Spark pages show side-by-side language parity, while Trino pages document query/result equivalence without calling SQL “Scala” or the Python client “PySpark.”

The [execution-mode matrix](Scenario-Execution-Modes.md) records which notebook scenarios also have production orchestration. A paired notebook is always an executable teaching surface; it does not imply that a production DAG exists. For the two Trino pairs, notebook CTAS cells are an educational direct-write path and do not enforce production provenance, snapshot checks, or serialization. Use `tpch_bi_query` or `nyc_taxi_trino_daily` for production; their durable metadata-DB XCom result is not an Iceberg table.
The TPC-H star-schema, MovieLens feature-engineering, and GH Archive
`json_flatten-gh_archive-spark-iceberg` / `sessionization-gh_archive-spark-iceberg` walkthroughs
document notebook-equivalent transforms behind the production `tpch_star_schema`,
`movielens_feature_pipeline`, and `gh_archive_flatten_sessionization` applications. Their notebooks
are educational parity surfaces, not supported production write paths, because they can directly
replace the same tables without production provenance, validation, or serialization.

Update a walkthrough alongside its source notebooks, then run `make docs-check`. The aggregate gate verifies that every paired scenario has exactly one manifest-owned walkthrough and projects it to the site and wiki.

## 1. Batch

- [batch_ingest-nyc_taxi-spark-iceberg](Notebook-Batch-Ingest-Nyc-Taxi-Spark-Iceberg.md)
- [medallion-nyc_taxi-spark-iceberg](Notebook-Medallion-Nyc-Taxi-Spark-Iceberg.md)

## 2. Streaming

- [streaming_ingest-events-spark-iceberg](Notebook-Streaming-Ingest-Events-Spark-Iceberg.md)
- [streaming_ingest-gh_archive-spark-iceberg](Notebook-Streaming-Ingest-Gh-Archive-Spark-Iceberg.md)
- [streaming_windows-events-spark-iceberg](Notebook-Streaming-Windows-Events-Spark-Iceberg.md)
- [cdc_streaming-online_retail-spark-iceberg](Notebook-Cdc-Streaming-Online-Retail-Spark-Iceberg.md)

## 3. Quality / Modeling

- [data_quality-nyc_taxi-spark-iceberg](Notebook-Data-Quality-Nyc-Taxi-Spark-Iceberg.md)
- [schema_evolution-gh_archive-spark-iceberg](Notebook-Schema-Evolution-Gh-Archive-Spark-Iceberg.md)
- [star_schema-tpch-spark-iceberg](Notebook-Star-Schema-Tpch-Spark-Iceberg.md)
- [feature_engineering-movielens-spark-iceberg](Notebook-Feature-Engineering-Movielens-Spark-Iceberg.md)
- [scd2-online_retail-spark-iceberg](Notebook-Scd2-Online-Retail-Spark-Iceberg.md)

## 4. Ops

- [time_travel-nyc_taxi-spark-iceberg](Notebook-Time-Travel-Nyc-Taxi-Spark-Iceberg.md)
- [table_maintenance-nyc_taxi-spark-iceberg](Notebook-Table-Maintenance-Nyc-Taxi-Spark-Iceberg.md)
- [incremental_upsert-online_retail-spark-iceberg](Notebook-Incremental-Upsert-Online-Retail-Spark-Iceberg.md)

## 5. SQL / Analytics

- [bi_query-tpch-trino-iceberg](Notebook-Bi-Query-Tpch-Trino-Iceberg.md)
- [federated_query-nyc_taxi-trino-iceberg](Notebook-Federated-Query-Nyc-Taxi-Trino-Iceberg.md)
- [join_optimization-tpch-spark-iceberg](Notebook-Join-Optimization-Tpch-Spark-Iceberg.md)

## 6. Semi-structured

- [json_flatten-gh_archive-spark-iceberg](Notebook-Json-Flatten-Gh-Archive-Spark-Iceberg.md)
- [sessionization-gh_archive-spark-iceberg](Notebook-Sessionization-Gh-Archive-Spark-Iceberg.md)

## 7. See Also

- [Scenario Catalog](Scenarios.md)
- [Execution-mode matrix](Scenario-Execution-Modes.md)
- [Spark Apps](Spark-Apps.md)
