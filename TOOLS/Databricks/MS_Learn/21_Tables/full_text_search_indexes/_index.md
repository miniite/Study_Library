---
id: "TOOLS/Databricks/MS_Learn/21_Tables/full_text_search_indexes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full-text search indexes on Unity Catalog managed tables

**Learn page, split into 5 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes)

<!-- explainer:start -->
> **From Microsoft Learn** - Accelerate substring and word lookups against text columns in Unity Catalog managed tables on Azure Databricks using full-text search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **SQL: Full-Text Search Index for Unity Catalog managed tables** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Finding rows that contain a specific word or substring, such as an error code in log messages, can require scanning large amounts of text. A full-text search index accelerates lookups on one or more text columns of a managed Delta Lake or Iceberg table. The index supports substring matching and word matching. When you query the table with the `search` or `isearch` functions, Azure Databricks uses the index to skip files that can't contain matching rows. This significantly reduces the amount of data scanned, especially for selective lookups.

Important

Indexes created during the Beta release aren't guaranteed to be compatible with later releases. When the feature reaches Public Preview, you must drop existing indexes and create new ones.

## Sections (read in order)

1. [When to use full-text search indexes + Requirements](<01_When_to_use_full_text_search_index.md>)
2. [Create a full-text search index](<02_Create_a_full_text_search_index.md>)
3. [Query data using `search` and `isearch`](<03_Query_data_using_search_and_isearc.md>)
4. [Manage indexes](<04_Manage_indexes.md>)
5. [Limitations](<05_Limitations.md>)
