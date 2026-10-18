---
id: "TOOLS/Databricks/MS_Learn/25_Administration/data_classification"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data classification system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-classification)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to read and query the data classification results system table to understand detected sensitive data across your metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-classification](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page outlines the data classification results table schema and includes sample queries. The table stores detections for sensitive data classes at the column level across enabled catalogs in your metastore.

**Table path**: `system.data_classification.results`

Important

Do not apply a [table-level row filter or column mask](<../27_Unity_Catalog/filters_and_masks/_index.md>) (configured directly on the table with `ALTER TABLE ... SET ROW FILTER` or `ALTER TABLE ... ALTER COLUMN ... SET MASK`) to the `system.data_classification.results` table. Data classification manages writes to this table, and a table-level row filter or column mask will interfere with the system and fail the scan.

This limitation applies only to table-level row filters and column masks. [ABAC policies](<../27_Unity_Catalog/policies/_index.md>) do not affect the scans and are not blocked.

## Data classification results table schema

The data classification results system table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `latest_detected_time` | timestamp | As-of time when the column was most recently scanned. | `2025-06-27T12:34` |
| `first_detected_time` | timestamp | Time when the column detection was first recorded. | `2025-06-27T12:34` |
| `catalog_id` | string | ID of the catalog. | `3f1a7d6e-9c59-...` |
| `table_id` | string | ID of the table. | `3f1a7d6e-9c59-...` |
| `catalog_name` | string | Catalog name. | `main_catalog` |
| `schema_name` | string | Schema name. | `public` |
| `table_name` | string | Table name. | `sales_data` |
| `column_name` | string | Column name. | `customer_email` |
| `data_type` | string | Data type of the column. Complex types include full struct definitions. | `struct<name:string, age:int>` |
| `class_tag` | string | Tag for the detected entity or tag key and optional value. | `class.us_ssn` or `pii: confidential` |
| `samples` | `array<string>` | Up to five sample values that matched the detection. | `["a@b.com", ...]` |
| `confidence` | string | Confidence of detection. Either `HIGH` or `LOW` | `HIGH` |
| `frequency` | float | Estimation of the proportion of matching rows in the sample. Between 0 and 1. | `0.87` |

## Example queries

Replace parameter values with your own before running.

### Get all detections for a table

```sql
SELECT *
FROM system.data_classification.results
WHERE
  catalog_name = "c"
  AND schema_name = "s"
  AND table_name = "t";
```

### Get all high confidence detections

```sql
SELECT *
FROM system.data_classification.results
WHERE
  catalog_name = "c"
  AND schema_name = "s"
  AND table_name = "t"
  AND confidence = "HIGH";
```

### Get number of tables impacted by a specific classification

```sql
SELECT
  class_tag,
  COUNT(DISTINCT catalog_name, schema_name, table_name) AS num_tables
FROM
  system.data_classification.results
WHERE
  class_tag IS NOT NULL
GROUP BY class_tag;
```

### Get number of users who queried tables with sensitive data in last 30 days

```sql
WITH table_accesses AS (
  SELECT
    IFNULL(
      request_params.full_name_arg,
      CONCAT(request_params.catalog_name, '.', request_params.schema_name, '.', request_params.name)
    ) AS table_full_name,
    COUNT(DISTINCT user_identity.email) AS num_users
  FROM
    system.access.audit
  WHERE
    action_name IN ("createTable", "getTable", "updateTable", "deleteTable")
    AND (
      -- For performance, limit the blast radius of the audit log query to only the current catalog
      request_params.catalog_name = :catalog_name OR
      request_params.full_name_arg LIKE :catalog_name || '%'
    )
    AND event_time >= DATE_SUB(current_date(), 30)
  GROUP BY table_full_name
),
sensitive_tables AS (
  SELECT
    DISTINCT CONCAT(catalog_name, '.', schema_name, '.', table_name) AS table_full_name
  FROM
    system.data_classification.results
  WHERE class_tag IS NOT NULL
)

SELECT
  st.table_full_name,
  ta.num_users
FROM
  sensitive_tables st
  JOIN table_accesses ta
  ON st.table_full_name = ta.table_full_name
```
