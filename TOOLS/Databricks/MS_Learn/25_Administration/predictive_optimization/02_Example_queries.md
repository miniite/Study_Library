---
id: "TOOLS/Databricks/MS_Learn/25_Administration/predictive_optimization/02_Example_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Predictive optimization system table reference - Example queries

[← Delivery considerations + Predictive optimization table schema](<01_Delivery_considerations_Predictive.md>) · [overview ↑](<_index.md>) · section 2/2 of [Predictive optimization system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn to read and query the predictive optimization operation history system table to gain insight into how predictive optimization operates in your workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections include sample queries you can use to gain insights into the predictive optimization system table. For these queries to work, you need to replace the parameter values with your own values.

This article includes the following example queries:

- [How many estimated DBUs has predictive optimization used in the last 30 days?](#how-many-estimated-dbus-has-predictive-optimization-used-in-the-last-30-days)
- [On which tables did predictive optimization spend the most in the last 30 days (estimated cost)?](#on-which-tables-did-predictive-optimization-spend-the-most-in-the-last-30-days-estimated-cost)
- [On which tables is predictive optimization performing the most operations?](#on-which-tables-is-predictive-optimization-performing-the-most-operations)
- [For a given catalog, how many total bytes have been compacted?](#for-a-given-catalog-how-many-total-bytes-have-been-compacted)
- [What tables had the most bytes vacuumed?](#what-tables-had-the-most-bytes-vacuumed)
- [What is the success rate for operations run by predictive optimization?](#what-is-the-success-rate-for-operations-run-by-predictive-optimization)

### How many estimated DBUs has predictive optimization used in the last 30 days?

```sql
SELECT SUM(usage_quantity)
  FROM system.storage.predictive_optimization_operations_history
  WHERE
    usage_unit = "ESTIMATED_DBU"
    AND timestampdiff(day, start_time, Now()) < 30;
```

To find the same value for a specific ETL pipeline, you can first find the tables in that pipeline, and then search for the DBUs:

```sql
-- Find all full table names for the pipeline:
WITH pipeline_mapping AS (
  SELECT DISTINCT target_table_full_name AS target_table_name
  FROM system.access.table_lineage
  WHERE entity_type = 'PIPELINE' AND entity_id = :pipeline_id
)
-- Select all operations for any table in that pipeline:
SELECT SUM(usage_quantity)
  FROM system.storage.predictive_optimization_operations_history
  WHERE
    CONCAT_WS('.', catalog_name, schema_name, table_name)
      IN ( SELECT target_table_name FROM pipeline_mapping)
    AND usage_unit = "ESTIMATED_DBU"
    AND timestampdiff(day, start_time, Now()) < 30;
```

### On which tables did predictive optimization spend the most in the last 30 days (estimated cost)?

```sql
SELECT
  metastore_name,
  catalog_name,
  schema_name,
  table_name,
  SUM(usage_quantity) as totalDbus
FROM system.storage.predictive_optimization_operations_history
WHERE
  usage_unit = "ESTIMATED_DBU"
  AND timestampdiff(day, start_time, Now()) < 30
GROUP BY ALL
ORDER BY totalDbus DESC;
```

### On which tables is predictive optimization performing the most operations?

```sql
SELECT
  metastore_name,
  catalog_name,
  schema_name,
  table_name,
  operation_type,
  COUNT(DISTINCT operation_id) as operations
FROM system.storage.predictive_optimization_operations_history
GROUP BY ALL
ORDER BY operations DESC;
```

### For a given catalog, how many total bytes have been compacted?

```sql
SELECT
  schema_name,
  table_name,
  SUM(operation_metrics["amount_of_data_compacted_bytes"]) as bytesCompacted
FROM system.storage.predictive_optimization_operations_history
WHERE
  metastore_name = :metastore_name
  AND catalog_name = :catalog_name
  AND operation_type = "COMPACTION"
GROUP BY ALL
ORDER BY bytesCompacted DESC;
```

### What tables had the most bytes vacuumed?

```sql
SELECT
  metastore_name,
  catalog_name,
  schema_name,
  table_name,
  SUM(operation_metrics["amount_of_data_deleted_bytes"]) as bytesVacuumed
FROM system.storage.predictive_optimization_operations_history
WHERE operation_type = "VACUUM"
GROUP BY ALL
ORDER BY bytesVacuumed DESC;
```

### What is the success rate for operations run by predictive optimization?

```sql
WITH operation_counts AS (
  SELECT
    COUNT(DISTINCT (CASE WHEN operation_status = "SUCCESSFUL" THEN operation_id END)) as successes,
    COUNT(DISTINCT operation_id) as total_operations
  FROM system.storage.predictive_optimization_operations_history
 )
SELECT successes / total_operations as success_rate
FROM operation_counts;
```
