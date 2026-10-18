---
id: "TOOLS/Databricks/MS_Learn/21_Tables/full_text_search_indexes/04_Manage_indexes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full-text search indexes on Unity Catalog managed tables - Manage indexes

[← Query data using `search` and `isearch`](<03_Query_data_using_search_and_isearc.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Full-text search indexes on Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Accelerate substring and word lookups against text columns in Unity Catalog managed tables on Azure Databricks using full-text search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Full-text search indexes don't update automatically when the base table changes. See [Refresh an index](#refresh-indexes).

Azure Databricks maintains query correctness, regardless of index freshness. When a table contains non-indexed data, the query uses the existing index to accelerate access to the indexed records and uses a table scan for the non-indexed records.

Use these operations to manage full-text search indexes:

### Describe or view an index

To view information about an index:

```sql
DESCRIBE INDEX log_idx;
```

### Refresh an index

Full-text search indexes don't update automatically when the base table changes.

To update the index, adding entries for new rows:

```sql
REFRESH INDEX log_idx;
```

`REFRESH INDEX` is an incremental, append-only operation. It indexes new data but doesn't remove entries for deleted rows.

To update the index, both adding entries for new rows and removing entries for deleted rows, use `REFRESH INDEX ... FULL`:

```sql
REFRESH INDEX log_idx FULL;
```

A full refresh requires more compute resources than an incremental refresh. Over time, incremental refreshes accumulate stale entries, which increase the size of the index and negatively affect performance.

### Drop an index

To drop an index, run:

```sql
DROP INDEX log_idx;
```

To avoid an error for missing indexes, use:

```sql
DROP INDEX IF EXISTS log_idx;
```

Note

If you drop the base table, the command also drops the full-text search indexes.
