<!-- AUTO-GENERATED — do not edit; run scripts/build_docs.py -->
# Datasets

`data-eng-lab` lands a curated set of five standard open datasets into MinIO's `landing` bucket, driven by a declarative registry. Each dataset comes in multiple scale levels (`tiny`, `small`, `medium`) to support CI, local development, and heavier analytical workloads.

## 4.1 Registry

`datasets/registry.yaml` declares each dataset with the following properties:

| Property | Description |
|---|---|
| `format` | File format: `parquet`, `csv`, or `json.gz` |
| `license` | Dataset license |
| `landing_prefix` | MinIO object key prefix (e.g. `nyc_taxi/`) |
| `fetch.kind` | `http` for direct downloads with optional `unzip`, `tpch` for DuckDB-generated TPC-H |
| `fetch.scale_params` | Per-scale parameters (`tiny` / `small` / `medium`) |

The registry is schema-validated by the repo verifier. Adding a dataset requires only a new entry in this file and a corresponding fetch function — no code change to the core pipeline is needed.

## 4.2 Current Datasets

| Dataset | Shape | Format | Fetch | Scenarios |
|---|---|---|---|---|
| `nyc_taxi` | Columnar analytical | Parquet | http | batch_ingest, data_quality, medallion, federated_query, table_maintenance, time_travel, join_optimization, star_schema, bi_query, incremental_upsert, scd2 |
| `gh_archive` | Semi-structured JSON events | JSON.gz | http | json_flatten, schema_evolution, sessionization, streaming_ingest |
| `movielens` | Rating and join data | CSV | http (unzip) | feature_engineering |
| `online_retail` | Transactional retail invoices | CSV | http (unzip) | incremental_upsert, scd2, cdc_streaming |
| `tpch` | Benchmark star-schema | Parquet | tpch (DuckDB) | star_schema, join_optimization, bi_query |

## 4.3 Adding a Dataset

1. Add an entry to `datasets/registry.yaml` with `format`, `license`, `landing_prefix`, `fetch.kind`, and `fetch.scale_params`.
2. Add a fetch function in `scripts/download_datasets.py` if `fetch.kind` is not `http` or `tpch`.
3. Run `make datasets SCALE=tiny` to land the dataset in MinIO.
4. Verify with `uv run python scripts/download_datasets.py --dry-run`.
5. Create a scenario folder and write the notebooks.

## 4.4 Usage

```bash
make up                  # boot the Atlas data-eng track (MinIO must be running)
make datasets            # land the 'small' tier
make datasets SCALE=tiny # CI-sized subset
make datasets SCALE=medium # more data; heavier queries
uv run python scripts/download_datasets.py --scale medium --only nyc_taxi
uv run python scripts/download_datasets.py --dry-run    # show what would be landed
```

The downloader reads MinIO credentials and the published S3 port from `infra/.env` and is idempotent — existing objects are skipped unless `--force` is specified.

## 4.5 Related Scenarios by Dataset

### NYC Taxi (`nyc_taxi`)
- [[Scenario-batch_ingest-nyc_taxi-spark-iceberg]]
- [[Scenario-medallion-nyc_taxi-spark-iceberg]]
- [[Scenario-data_quality-nyc_taxi-spark-iceberg]]
- [[Scenario-time_travel-nyc_taxi-spark-iceberg]]
- [[Scenario-table_maintenance-nyc_taxi-spark-iceberg]]
- [[Scenario-federated_query-nyc_taxi-trino-iceberg]]

### TPC-H (`tpch`)
- [[Scenario-star_schema-tpch-spark-iceberg]]
- [[Scenario-join_optimization-tpch-spark-iceberg]]
- [[Scenario-bi_query-tpch-trino-iceberg]]

### MovieLens (`movielens`)
- [[Scenario-feature_engineering-movielens-spark-iceberg]]

### Online Retail (`online_retail`)
- [[Scenario-incremental_upsert-online_retail-spark-iceberg]]
- [[Scenario-scd2-online_retail-spark-iceberg]]
- [[Scenario-cdc_streaming-online_retail-spark-iceberg]]

### GitHub Archive (`gh_archive`)
- [[Scenario-streaming_ingest-events-spark-iceberg]]
- [[Scenario-streaming_ingest-gh_archive-spark-iceberg]]
- [[Scenario-streaming_windows-events-spark-iceberg]]
- [[Scenario-json_flatten-gh_archive-spark-iceberg]]
- [[Scenario-sessionization-gh_archive-spark-iceberg]]

## 4.6 See Also

- [[Scenario-index]]
- [[Lakehouse]]
