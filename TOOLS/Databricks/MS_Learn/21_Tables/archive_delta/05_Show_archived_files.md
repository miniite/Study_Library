---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/05_Show_archived_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - Show archived files

[← Enable archival support](<04_Enable_archival_support.md>) · [Limitations →](<06_Limitations.md>) · section 5/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To identify files that must be restored to complete a given query, use `SHOW ARCHIVED FILES`.

```sql
SHOW ARCHIVED FILES FOR table_name [ WHERE predicate ];
```

This operation returns filenames for archived files as a Spark DataFrame. Restore the necessary archived files following documented instructions from your object storage provider. See [Restore archived files](#restore).

For information on how Azure Databricks checks for restored data, see [How does Azure Databricks sample for restored data?](#sampling).

Note

During this operation, Delta Lake only has access to the data statistics contained in the transaction log. By default, these are the statistics collected on the first 32 columns in the table:

- Minimum values
- Maximum values
- Null counts
- Total number of records

The files returned include all archived files that must be read to determine whether or not records fulfilling a predicate exist in the file. Databricks recommends providing predicates that include fields on which data is partitioned, z-ordered, or clustered to reduce the number of files that must be restored.

## Restore archived files

To identify all files that require restoration, use `SHOW ARCHIVED FILES` to view the list of archived files.

Use the rehydrate APIs to restore files to an online storage tier. See [Blob rehydration from the archive tier](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview).

After restoring the files in your cloud provider storage, you can query your table. Archival support automatically recognizes the restored files. For information on how Azure Databricks checks for restored data, see [How does Azure Databricks sample for restored data?](#sampling).

## Update or delete archived data

The operation fails if you run a `MERGE`, `UPDATE`, or `DELETE` operation that impacts data in archived files. You must restore data to a storage tier that supports fast retrieval to run these operations. Use `SHOW ARCHIVED FILES` to determine the files that you must restore (see [Restore archived files](#restore)).

## How does Azure Databricks sample for restored data?

When Azure Databricks prepares a scan over a table with archival support enabled, it samples files older than the specified retention period required by the query to determine whether or not files have been restored. If the results indicate the sampled files presumed to be archived have been restored, Azure Databricks assumes all files for the query have been restored and the query processes. Results include data from the files marked for archival.

Sampling may not apply to all queries, see [Limitations](#limitations).
