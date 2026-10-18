---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tune_file_size/03_Optimized_writes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Control data file size - Optimized writes

[← Auto compaction](<02_Auto_compaction.md>) · [Set a target file size →](<04_Set_a_target_file_size.md>) · section 3/6 of [Control data file size](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Configure target file size for Delta Lake and Apache Iceberg tables on Azure Databricks using auto compaction, optimized writes, or manual tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Optimized writes improve file size as data is written and benefit subsequent reads on the table.

Optimized writes are most effective for partitioned tables, as they reduce the number of small files written to each partition. Writing fewer large files is more efficient than writing many small files, but you might still see an increase in write latency because data is shuffled before being written.

The following image demonstrates how optimized writes works:

![Optimized writes](<../../_media/optimized_writes_da5f60_573627.png>)

Note

If you use optimized writes, Databricks recommends that you don't run `coalesce(n)` or `repartition(n)` just before a write to control the number of files written.

Optimized writes are enabled by default for the following operations:

- `MERGE`
- `UPDATE` with subqueries
- `DELETE` with subqueries

Optimized writes are also enabled for `CTAS` statements and `INSERT` operations when using SQL warehouses. In Databricks Runtime 13.3 LTS and above, all tables registered in Unity Catalog have optimized writes enabled for `CTAS` statements and `INSERT` operations for partitioned tables.

Optimized writes can be enabled at the table or session level using the following settings:

- Table property: `autoOptimize.optimizeWrite`
- SparkSession setting: `spark.databricks.delta.optimizeWrite.enabled` (Delta) or `spark.databricks.iceberg.optimizeWrite.enabled` (Iceberg)

These settings accept the following options:

| Options | Behavior |
| --- | --- |
| `true` | Use 128 MB as the target file size. |
| `false` | Turns off optimized writes. Can be set at the session level to override optimized writes for all tables modified in the workload. |
