---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tune_file_size/02_Auto_compaction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Control data file size - Auto compaction

[← When to run `OPTIMIZE`](<01_When_to_run_OPTIMIZE.md>) · [Optimized writes →](<03_Optimized_writes.md>) · section 2/6 of [Control data file size](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Configure target file size for Delta Lake and Apache Iceberg tables on Azure Databricks using auto compaction, optimized writes, or manual tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Auto compaction combines small files within table partitions to reduce small file problems. It runs synchronously on the cluster that performs the write, after the write succeeds, and only compacts files that haven't been compacted previously.

Auto compaction and predictive optimization are independent features that can be used separately or together. Auto compaction runs on the cluster performing the write, while predictive optimization runs maintenance operations asynchronously using serverless compute.

Use the following settings to configure auto compaction:

| Setting | Delta | Iceberg | Description |
| --- | --- | --- | --- |
| Enable auto compaction (table property) | `autoOptimize.autoCompact` | `autoOptimize.autoCompact` | Enables auto compaction at the table level. |
| Enable auto compaction (Spark session) | `spark.databricks.delta.autoCompact.enabled` | `spark.databricks.iceberg.autoCompact.enabled` | Enables auto compaction at the session level. |
| Maximum output file size | `spark.databricks.delta.autoCompact.maxFileSize` | `spark.databricks.iceberg.autoCompact.maxFileSize` | Controls the target output file size. |
| Minimum files to trigger compaction | `spark.databricks.delta.autoCompact.minNumFiles` | `spark.databricks.iceberg.autoCompact.minNumFiles` | Sets the minimum number of small files required in a partition or table to trigger auto compaction. |

These settings accept the following options:

| Options | Behavior |
| --- | --- |
| `auto` (recommended) | Tunes target file size while respecting other autotuning functionality. |
| `legacy` | Alias for `true`. |
| `true` | Use 128 MB as the target file size. No dynamic sizing. |
| `false` | Turns off auto compaction. Can be set at the session level to override auto compaction for all tables modified in the workload. |

Note

Azure Databricks recommends using autotuning to control output file size based on table size. See [Autotune file size based on table size](#autotune-table).

To confirm that auto compaction ran on a table, review the table history. Auto compaction appears as an `OPTIMIZE` operation with the `operationParameters.auto` field set to `true`. A manually run `OPTIMIZE` command has `auto` set to `false`. See [Identify the type of `OPTIMIZE` operation](<../history/_index.md>).
