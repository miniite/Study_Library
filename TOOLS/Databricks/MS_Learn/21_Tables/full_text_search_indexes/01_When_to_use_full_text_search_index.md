---
id: "TOOLS/Databricks/MS_Learn/21_Tables/full_text_search_indexes/01_When_to_use_full_text_search_index"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full-text search indexes on Unity Catalog managed tables - When to use full-text search indexes + Requirements

[← overview](<_index.md>) · [Create a full-text search index →](<02_Create_a_full_text_search_index.md>) · section 1/5 of [Full-text search indexes on Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Accelerate substring and word lookups against text columns in Unity Catalog managed tables on Azure Databricks using full-text search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use full-text search indexes

Create a full-text search index when:

- You regularly search one or more text columns of a large managed table for words or substrings.
- The search pattern appears in a small fraction of the table's files. Indexes accelerate these selective lookups the most.
- You can write the queries using the `search` or `isearch` functions. See [Query data using `search` and `isearch`](#query-data-using-search-and-isearch).

Don't create an index on a table that uses a feature listed in [Limitations](#limits), such as row-level security or column masks. Azure Databricks ignores the index on those tables.

Full-text search indexes have requirements for compute, base table and schema permissions, and base table configuration.

### Compute

Full-text search indexes are available only in Databricks Runtime 18.2 and above, and you must enable this Beta feature in your workspace settings. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

### Permissions

To create a search index:

- You must have the `MODIFY` permission for the table referenced in the search index.
- You must have the `CREATE TABLE` permission on the parent schema. A schema owner or user with the MANAGE privilege can grant you `CREATE TABLE` privileges on the schema.

### Table configuration

Before you create a full-text search index, the base table must meet all of these requirements:

- You must create the index in the same catalog and schema as the base table.
- The table is a managed Delta Lake table or a managed Iceberg table.
- Row tracking is enabled (`delta.enableRowTracking = true`). See [Row tracking in Azure Databricks](<../row_tracking.md>).
- Indexed columns are of type `STRING`, `VARIANT`, `STRUCT`, or `ARRAY`. `STRING` columns use the `UTF8_BINARY` collation.
- A `STRUCT` column contains at least one `STRING`, `VARIANT`, or `ARRAY` leaf field at any nesting depth; other leaf fields are ignored.
- The table doesn't use any features from the list of limitations, including: OpenSharing, shallow cloning, attribute-based access controls, row-level security policies, and column masks. See [Limitations](#limits).

For information about table protocol requirements, which apply to both Delta Lake and Iceberg tables, see [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).
