---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/07_Audit_information"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Audit information

[← Vacuum and low retention thresholds](<06_Vacuum_and_low_retention_threshold.md>) · [overview ↑](<_index.md>) · section 7/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`VACUUM` commits audit information to the transaction log. Query the audit events using `DESCRIBE HISTORY`.

By default, audit logging is enabled on all platforms for Unity Catalog managed tables. Control vacuum audit logging with the `vacuum.logging` Spark configuration:

### Delta

```sql
SET spark.databricks.delta.vacuum.logging.enabled = true
```

### Iceberg

```sql
SET spark.databricks.iceberg.vacuum.logging.enabled = true
```

To apply this configuration for an entire workspace, across all clusters, use a cluster policy and add the following to the policy JSON:

### Delta

```json
{
  "spark_conf.spark.databricks.delta.vacuum.logging.enabled": {
    "type": "fixed",
    "value": "true"
  }
}
```

### Iceberg

```json
{
  "spark_conf.spark.databricks.iceberg.vacuum.logging.enabled": {
    "type": "fixed",
    "value": "true"
  }
}
```

See [Create and manage compute policies](<../../25_Administration/policies/_index.md>).

Note

Audit logging is also enabled by default for external tables.
