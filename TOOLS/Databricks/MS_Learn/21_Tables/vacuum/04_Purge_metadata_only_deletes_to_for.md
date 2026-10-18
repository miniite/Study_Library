---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/04_Purge_metadata_only_deletes_to_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Purge metadata-only deletes to force data rewrite

[← Full versus lite mode](<03_Full_versus_lite_mode.md>) · [Cluster size recommendations for vacuum →](<05_Cluster_size_recommendations_for_v.md>) · section 4/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `REORG TABLE` command with the `APPLY (PURGE)` syntax allows you to rewrite data to apply soft-deletes. Soft-deletes do not rewrite data or delete data files, but rather use metadata files to indicate that some data values have changed. See [REORG TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-reorg-table).

Operations that create soft-deletes include the following:

- Dropping columns with [column mapping](<../column_mapping.md>) enabled.
- Any data modifications with deletion vectors enabled.

With soft-deletes enabled, old data may remain physically present in the table's current files even after the data has been deleted or updated. To remove this data physically from the table, complete the following steps:

1. Run `REORG TABLE ... APPLY (PURGE)`. After doing this, the old data is no longer present in the table's *current* files, but it is still present in the older files that are used for time travel.
2. Run `VACUUM` to delete these older files.

`REORG TABLE` creates a new version of the table as the operation completes. All table versions in the history prior to this transaction refer to older data files. Conceptually, this is similar to the `OPTIMIZE` command, where data files are rewritten even though data in the current table version stays consistent.

Important

Data files are only deleted when the files have *expired* according to the `VACUUM` retention period. This means that the `VACUUM` must be done with a delay after the `REORG` to guarantee that the older files have expired. The retention period of `VACUUM` can be reduced to shorten the required waiting time, at the cost of reducing the maximum history that is retained.
