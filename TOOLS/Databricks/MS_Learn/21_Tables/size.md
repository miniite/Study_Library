---
id: "TOOLS/Databricks/MS_Learn/21_Tables/size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table size on Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/size)

<!-- explainer:start -->
> **From Microsoft Learn** - On Azure Databricks, reported table size differs from cloud storage directory size because old data files are retained for time travel. Use `VACUUM` and predictive optimization to understand and reclaim storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/size](https://learn.microsoft.com/en-us/azure/databricks/tables/size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The table size reported for Delta Lake and Apache Iceberg tables differs from the total size of corresponding file directories in cloud object storage. These data formats retain previous versions of data files to allow for time travel queries. Data files are only removed when `VACUUM` runs after the retention threshold passes. See [Remove unused data files with vacuum](<vacuum/_index.md>).

## Why table size differs from directory size

Table sizes reported in Azure Databricks through UIs and `DESCRIBE` commands refer to the total size of data files in storage for those files referenced in the current version of the table. Most operations that write to tables require rewriting underlying data files, and retain old data files to allow for time travel queries.

Note

If you regularly delete or update records in tables, deletion vectors can accelerate queries and reduce the total size of data files. See [Deletion vectors in Databricks](<deletion_vectors.md>).

## Compute storage metrics for a table

**Applies to:** ![check marked yes](<../_media/check_b125d0_a9c719.png>) Databricks Runtime 18.0 and above

To understand why the total storage size differs from the table size, use `ANALYZE TABLE … COMPUTE STORAGE METRICS`. This command shows a detailed breakdown of storage allocation, helping you:

- **Identify cost optimization opportunities**: See how much storage can be reclaimed with `VACUUM`
- **Analyze time travel overhead**: Understand the cost of retaining historical data
- **Track storage patterns**: Monitor how table storage evolves over time by running the command periodically
- **Audit storage across tables**: Run the command in a loop to analyze your entire data estate

The command returns comprehensive metrics including:

- **Total storage size**: Complete footprint including all data, metadata, and logs
- **Active data**: Size of current table version
- **Vacuumable data**: Space that can be reclaimed
- **Time travel data**: Historical data for rollbacks

This is particularly valuable for Unity Catalog managed tables where Azure Databricks automatically manages storage through [predictive optimization](<predictive_optimization/_index.md>).

See [ANALYZE TABLE … COMPUTE STORAGE METRICS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-analyze-compute-storage-metrics) for complete syntax and examples.

## Use predictive optimization to control data size

Databricks recommends using Unity Catalog managed tables with predictive optimization enabled. With managed tables and predictive optimization, Databricks automatically runs `OPTIMIZE` and `VACUUM` commands to prevent buildup of unused data files. Expect there to always be a difference in size between the current version of a table and the total size of data files in cloud object storage. Data files not referenced in the current version are required to support time travel queries. See [Predictive optimization for Unity Catalog managed tables](<predictive_optimization/_index.md>).

## `VACUUM` storage metrics

When you clean up unused data files with `VACUUM` or use `DRY RUN` to preview the files set for removal, metrics report the number of files and size of data removed. The size and number of files removed by `VACUUM` varies drastically, but it's common for the size of removed files to exceed the total size of the current version of the table.

## `OPTIMIZE` storage metrics

When `OPTIMIZE` runs on a target table, new data files combine records from existing data files. Changes committed during `OPTIMIZE` only affect data organization, and no changes to the underlying data contents occur. The total size of the underlying data files for the table increases after `OPTIMIZE` runs, because the new compacted files coexist in the containing directory with the old unoptimized data files.

The size of the table reported after `OPTIMIZE` is generally smaller than the size before `OPTIMIZE` runs, because the total size of data files referenced by the current table version decreases with data compaction. To remove the underlying data files, `VACUUM` must run after the retention threshold passes.

Note

You might see similar metrics for operations such as `REORG TABLE` or `DROP FEATURE`. All operations that require rewriting data files increase the total size of data in the containing directory until `VACUUM` removes data files no longer referenced in the current table version.
