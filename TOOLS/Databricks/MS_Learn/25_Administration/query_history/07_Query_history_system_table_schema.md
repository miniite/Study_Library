---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/07_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema - Understanding scan metrics

[← Query history system table schema - View the query profile for a record](<06_Query_history_system_table_schema.md>) · [Query history system table schema - Understanding query\_source column →](<08_Query_history_system_table_schema.md>) · section 7/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The query history table contains multiple metrics gathered during the scan. You can compute the following additional metrics from the table's columns:

- **`table_bytes`**: The total compressed size, in bytes, of the files in the scanned tables. Computed as `pruned_files_bytes + read_files_bytes`.
- **`table_files`**: The total number of files in the scanned tables. Computed as `read_files + pruned_files`.

Note

`read_bytes` is not directly comparable to `table_bytes`. `table_bytes`, `read_files_bytes`, and `pruned_files_bytes` are compressed, on-disk file sizes. Unlike those file sizes, `read_bytes` measures the data actually read after column and row-group pruning. It combines compressed data read from cloud storage with uncompressed data served from the disk cache, and it can increase further when reads are retried. As a result, `read_bytes` can exceed `table_bytes`.
