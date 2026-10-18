---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_2e9b9b/01_Clone_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clone a table on Azure Databricks - Clone types

[← overview](<_index.md>) · [Permissions →](<02_Permissions.md>) · section 1/4 of [Clone a table on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Clone a Delta Lake or Apache Iceberg table on Azure Databricks to create an independent copy at a specific version. Deep clones copy both data and metadata. Shallow clones copy only metadata and reference source data files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following clone types are available:

| Type | SQL Syntax | Description |
| --- | --- | --- |
| Deep clone | `CLONE` or `DEEP CLONE` | Copies both the data and metadata from the source table to the clone target, including stream metadata. A stream that writes to the source table can be stopped and continued on the clone target from where it left off. |
| Shallow clone | `SHALLOW CLONE` | Copies only the metadata from the source table to the clone target. Data files are not copied. Shallow clones are cheaper to create, because the operation uses less compute resources and storage space. |

Cloned metadata includes: schema, partitioning information, invariants, nullability, and `TBLPROPERTIES`. For deep clones only, stream and [`COPY INTO`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-copy-into) metadata are also cloned. Metadata not cloned are the table description, [user-defined commit metadata](<../custom_metadata.md>), Delta Lake [table history](<../history/_index.md>), and Unity Catalog properties, such as [tags](<../../06_Data_guides/tags/_index.md>).

Note

Streaming tables and materialized views don't support `CLONE`. You cannot use a streaming table or materialized view as the source or target of a deep or shallow clone. See [Limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table#st-limitations) and [Limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view#mv-limitations).

## Clone metrics

`CLONE` reports the following metrics as a single row DataFrame once the operation is complete:

- `source_table_size`: Size of the source table that's being cloned in bytes.
- `source_num_of_files`: The number of files in the source table.
- `num_removed_files`: If the table is being replaced, how many files are removed from the current table.
- `num_copied_files`: Number of files that were copied from the source (0 for shallow clones).
- `removed_files_size`: Size in bytes of the files that are being removed from the current table.
- `copied_files_size`: Size in bytes of the files copied to the table.

![Clone metrics example](<../../_media/clone_metrics_156110_84cf99.png>)
