---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/results"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Review anomaly detection logged results

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/results)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the results produced by anomaly detection on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/results](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/results); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, data quality monitoring scan results are stored in the `system.data_quality_monitoring.table_results` table. Only account admins can access this table, and they must grant access to others as needed. Data quality monitoring uses [default storage](<../25_Administration/default_storage.md>) to store the anomaly detection results. You are not billed for the storage.

Important

The results table `system.data_quality_monitoring.table_results` contains all results across the entire metastore and includes sample values from tables in each catalog. You should share this table only with users who are authorized to view metastore-wide data quality monitoring results.

## Anomaly detection result table schema

Each row in the results table corresponds to a single table in the schema that was scanned.

The table has the following schema:

| Column name | Contents (for `struct` data type) | Data type | Description | Example data |
| --- | --- | --- | --- | --- |
| `event_time` |  | timestamp | Time when the row was generated. | `2025-06-27T12:00:00` |
| `catalog_name` |  | string | Name of the catalog. Used to identify the table. | `main` |
| `schema_name` |  | string | Name of the schema. Used to identify the table. | `default` |
| `table_name` |  | string | Name of the table. Used to identify the table. | `events` |
| `catalog_id` |  | string | Stable ID for the catalog. | `3f1a7d6e-9c59-4b76-8c32-8d4c74e289fe` |
| `schema_id` |  | string | Stable ID for the schema. | `3f1a7d6e-9c59-4b76-8c32-8d4c74e289fe` |
| `table_id` |  | string | Stable ID for the table. | `3f1a7d6e-9c59-4b76-8c32-8d4c74e289fe` |
| `status` |  | string | Consolidated health status at the table level. `Unhealthy` if any check or group is unhealthy. | `Healthy`, `Unhealthy`, `Training`, `Error`, `Unknown` |
| `freshness` |  | struct | Freshness checks. |  |
|  | `status` | string | Overall freshness status. | `Unhealthy` |
|  | `commit_freshness` | [struct](#freshness) | Commit freshness check results. |  |
| `completeness` |  | struct | Completeness check results. |  |
|  | `status` | string | Status of completeness check. | `Unhealthy` |
|  | `total_row_count` | [struct](#row-count) | Total number of rows in the table over time. |  |
|  | `daily_row_count` | [struct](#row-count) | Number of rows added each day. |  |

### `commit_freshness` array structure

The `commit_freshness` struct contains the following:

| Item name | Data type | Description | Example data |
| --- | --- | --- | --- |
| `status` | string | Status of commit freshness check. | `Unhealthy` |
| `error_code` | string | Error message encountered during check. | `FAILED_TO_FIT_MODEL` |
| `last_value` | timestamp | Last commit timestamp. | `2025-06-27T11:30:00` |
| `predicted_value` | timestamp | Predicted time by which the table should have been updated. | `2025-06-27T11:45:00` |

### `total_row_count` and `daily_row_count` array structure

The `total_row_count` and `daily_row_count` structs contain the following:

| Item name | Data type | Description | Example data |
| --- | --- | --- | --- |
| `status` | string | Status of the check. | `Unhealthy` |
| `error_code` | string | Error message encountered during check. | `FAILED_TO_FIT_MODEL` |
| `last_value` | int | Number of rows observed in the last 24 hours. | `500` |
| `min_predicted_value` | int | Minimum expected number of rows in the last 24 hours. | `10` |
| `max_predicted_value` | int | Maximum expected number of rows in the last 24 hours. | `1000` |
