---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/06_Vacuum_and_low_retention_threshold"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Vacuum and low retention thresholds

[← Cluster size recommendations for vacuum](<05_Cluster_size_recommendations_for_v.md>) · [Audit information →](<07_Audit_information.md>) · section 6/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Databricks strongly recommends setting a retention interval of at least 7 days. If you have jobs that run for several days, long-running jobs might write files that are not yet committed. If your retention period is too short, `VACUUM` could delete these uncommitted files before the job completes.

There's a safety check to prevent you from running a dangerous `VACUUM` command. If you're certain that there are no operations running on this table that take longer than the retention interval you plan to specify, turn off this safety check by setting the `retentionDurationCheck` Spark configuration to `false`:

### Delta

```sql
SET spark.databricks.delta.retentionDurationCheck.enabled = false
```

### Iceberg

```sql
SET spark.databricks.iceberg.retentionDurationCheck.enabled = false
```
