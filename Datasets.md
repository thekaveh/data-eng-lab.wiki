# 4. Datasets

`data-eng-lab` lands a curated set of five standard open datasets into MinIO's `landing` bucket, driven by a declarative registry. Each dataset comes in multiple scale levels (`tiny`, `small`, `medium`) to support CI, local development, and heavier analytical workloads.

## 1. Registry

`datasets/registry.yaml` declares each dataset with the following properties:

| Property | Description |
|---|---|
| `format` | File format: `parquet`, `csv`, or `json.gz` |
| `license` | Dataset license |
| `landing_prefix` | MinIO object key prefix (e.g. `nyc_taxi/`) |
| `fetch.kind` | `http` for direct downloads with optional `unzip`, `tpch` for DuckDB-generated TPC-H |
| `fetch.scale_params` | Per-scale parameters (`tiny` / `small` / `medium`) |

The registry is schema-validated by the repo verifier. Adding a dataset requires only a new entry in this file and a corresponding fetch function — no code change to the core pipeline is needed.

## 2. Current Datasets

| Dataset | Shape | Format | Fetch | Scenarios |
|---|---|---|---|---|
| `nyc_taxi` | Columnar analytical | Parquet | http | `batch_ingest-nyc_taxi-spark-iceberg`, `data_quality-nyc_taxi-spark-iceberg`, `medallion-nyc_taxi-spark-iceberg`, `federated_query-nyc_taxi-trino-iceberg`, `table_maintenance-nyc_taxi-spark-iceberg`, `time_travel-nyc_taxi-spark-iceberg` |
| `gh_archive` | Semi-structured JSON events | JSON.gz | http | `json_flatten-gh_archive-spark-iceberg`, `schema_evolution-gh_archive-spark-iceberg`, `sessionization-gh_archive-spark-iceberg`, `streaming_ingest-gh_archive-spark-iceberg` (file source) |
| `movielens` | Rating and join data | CSV | http (unzip) | `feature_engineering-movielens-spark-iceberg` |
| `online_retail` | Transactional retail invoices | CSV | http (unzip) | `incremental_upsert-online_retail-spark-iceberg`, `scd2-online_retail-spark-iceberg`, `cdc_streaming-online_retail-spark-iceberg` |
| `tpch` | Benchmark star-schema | Parquet | tpch (DuckDB) | `star_schema-tpch-spark-iceberg`, `join_optimization-tpch-spark-iceberg`, `bi_query-tpch-trino-iceberg` |

## 3. Adding a Dataset

1. Add an entry to `datasets/registry.yaml` with `format`, `license`, `landing_prefix`, `fetch.kind`, and `fetch.scale_params`.
2. Add a fetch function in `scripts/download_datasets.py` if `fetch.kind` is not `http` or `tpch`.
3. Run `make datasets SCALE=tiny` to land the dataset in MinIO.
4. Verify with `uv run python scripts/download_datasets.py --dry-run`.
5. Create a scenario folder and write the notebooks.

## 4. Usage

```bash
make up                  # boot the Atlas data-eng track (MinIO must be running)
make datasets            # land the 'small' tier
make datasets SCALE=tiny # CI-sized subset
make datasets SCALE=medium # more data; heavier queries
uv run python scripts/download_datasets.py --scale medium --only nyc_taxi
uv run python scripts/download_datasets.py --dry-run    # show what would be landed
```

The downloader reads MinIO credentials and the published S3 port from `infra/.env` and is idempotent — existing objects are skipped unless `--force` is specified.

## 5. Related Scenarios by Dataset

### NYC Taxi (`nyc_taxi`)
- [batch_ingest-nyc_taxi-spark-iceberg](Batch-Ingest-Nyc-Taxi-Spark-Iceberg.md)
- [medallion-nyc_taxi-spark-iceberg](Medallion-Nyc-Taxi-Spark-Iceberg.md)
- [data_quality-nyc_taxi-spark-iceberg](Data-Quality-Nyc-Taxi-Spark-Iceberg.md)
- [time_travel-nyc_taxi-spark-iceberg](Time-Travel-Nyc-Taxi-Spark-Iceberg.md)
- [table_maintenance-nyc_taxi-spark-iceberg](Table-Maintenance-Nyc-Taxi-Spark-Iceberg.md)
- [federated_query-nyc_taxi-trino-iceberg](Federated-Query-Nyc-Taxi-Trino-Iceberg.md)

### TPC-H (`tpch`)
- [star_schema-tpch-spark-iceberg](Star-Schema-Tpch-Spark-Iceberg.md)
- [join_optimization-tpch-spark-iceberg](Join-Optimization-Tpch-Spark-Iceberg.md)
- [bi_query-tpch-trino-iceberg](Bi-Query-Tpch-Trino-Iceberg.md)

### MovieLens (`movielens`)
- [feature_engineering-movielens-spark-iceberg](Feature-Engineering-Movielens-Spark-Iceberg.md)

### Online Retail (`online_retail`)
- [incremental_upsert-online_retail-spark-iceberg](Incremental-Upsert-Online-Retail-Spark-Iceberg.md)
- [scd2-online_retail-spark-iceberg](Scd2-Online-Retail-Spark-Iceberg.md)
- [cdc_streaming-online_retail-spark-iceberg](Cdc-Streaming-Online-Retail-Spark-Iceberg.md)

### GitHub Archive (`gh_archive`)
- [streaming_ingest-gh_archive-spark-iceberg](Streaming-Ingest-Gh-Archive-Spark-Iceberg.md)
- [schema_evolution-gh_archive-spark-iceberg](Schema-Evolution-Gh-Archive-Spark-Iceberg.md)
- [json_flatten-gh_archive-spark-iceberg](Json-Flatten-Gh-Archive-Spark-Iceberg.md)
- [sessionization-gh_archive-spark-iceberg](Sessionization-Gh-Archive-Spark-Iceberg.md)

### Synthetic Events (producer-generated)
- [streaming_ingest-events-spark-iceberg](Streaming-Ingest-Events-Spark-Iceberg.md)
- [streaming_windows-events-spark-iceberg](Streaming-Windows-Events-Spark-Iceberg.md)

## 6. See Also

- [Scenario Catalog](Scenarios.md)
- [Lakehouse Architecture](Lakehouse.md)
