---
id: "TOOLS/Databricks/MS_Learn/25_Administration/data_quality_monitoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-quality-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data quality monitoring results system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-quality-monitoring)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to read and query the data quality monitoring results system table to understand table health and incidents across your metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-quality-monitoring](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-quality-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page outlines the data quality monitoring results system table schema and includes sample queries. The table stores results of freshness and completeness checks across all tables enabled for data quality monitoring in your metastore.

**Table path**: `system.data_quality_monitoring.table_results`

Only account admins can access this table, and they must grant access to others as needed. The system table uses [default storage](<default_storage.md>). Because it contains sample values, use caution when granting access to others.

## Data quality monitoring results table schema

The `system.data_quality_monitoring.table_results` table uses the following schema:

| Column name | Contents (for `struct` data type) | Data type | Description | Example data |
| --- | --- | --- | --- | --- |
| `event_time` |  | timestamp | Time when the row was generated. | `2025-06-27T12:00:00` |
| `catalog_name` |  | string | Name of the catalog. Used to identify the table. | `main` |
| `schema_name` |  | string | Name of the schema. Used to identify the table. | `default` |
| `table_name` |  | string | Name of the table. Used to identify the table. | `events` |
| `catalog_id` |  | string | Stable ID for the catalog. | `3f1a7d6e-9c59-4b76-8c32-8d4c74e289fe` |
| `schema_id` |  | string | Stable ID for the schema. | `3f1a7d6e-9c59-4b76-8c32-8d4c74e289fe` |
| `table_id` |  | string | Stable ID for the table. | `3f1a7d6e-9c59-4b76-8c32-8d4c74e289fe` |
| `status` |  | string | Consolidated health status at the table level. "Unhealthy" if any check or group is unhealthy. | `Healthy`, `Unhealthy`, `Unknown` |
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

## Example queries

Replace parameter values with your own before running.

### Get all current incidents in a schema

```sql
WITH latest_rows AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY table_id
            ORDER BY event_time DESC
        ) AS rn
    FROM
      system.data_quality_monitoring.table_results
    WHERE
      catalog_name = "c"
      AND schema_name = "s"
)

SELECT *
FROM latest_rows
WHERE
  rn = 1
  AND status = "Unhealthy"
```

### Get all tables in a schema that are currently impacted by a freshness issue

```sql
WITH latest_rows AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY table_id
            ORDER BY event_time DESC
        ) AS rn
    FROM
      system.data_quality_monitoring.table_results
    WHERE
      catalog_name = "c"
      AND schema_name = "s"
)

SELECT *
FROM latest_rows
WHERE rn = 1
  AND freshness.status = "Unhealthy"
```

### Get all historical records for a table

```sql
SELECT *
FROM system.data_quality_monitoring.table_results
WHERE
  catalog_name = "c"
  AND schema_name = "s"
  AND table_name = "t"
```
