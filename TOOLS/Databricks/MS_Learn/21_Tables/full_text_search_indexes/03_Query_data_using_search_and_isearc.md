---
id: "TOOLS/Databricks/MS_Learn/21_Tables/full_text_search_indexes/03_Query_data_using_search_and_isearc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full-text search indexes on Unity Catalog managed tables - Query data using `search` and `isearch`

[← Create a full-text search index](<02_Create_a_full_text_search_index.md>) · [Manage indexes →](<04_Manage_indexes.md>) · section 3/5 of [Full-text search indexes on Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Accelerate substring and word lookups against text columns in Unity Catalog managed tables on Azure Databricks using full-text search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has two SQL functions to test whether a search pattern is present in one or more text targets:

- `search`: Case-sensitive.
- `isearch`: Case-insensitive.

Select `search` or `isearch` based on your case-sensitivity requirement. When the indexed columns are covered by a full-text search index, Azure Databricks uses the index to skip files guaranteed not to contain matching rows. Search indexes do not affect results.

Indexes accelerate queries the most when the search pattern appears in a small fraction of the table's files.

```sql
search( target [, target ... ] , 'pattern' [, mode => 'substring' | 'word' ] )
isearch( target [, target ... ] , 'pattern' [, mode => 'substring' | 'word' ] )
```

### Arguments

`search` and `isearch` accept these arguments:

- `target` must be of type `STRING`, `VARIANT`, `STRUCT`, or `ARRAY`, the same types that indexing allows. Targets are deduplicated.
- `pattern` must be a non-null string literal.
- `mode` specifies how `pattern` matches each `target`:
  - `substring` (default): `pattern` is matched as a substring within each `target`.
  - `word`: `pattern` is split into word tokens using the same rule as the `split` tokenizer. The function returns true if every word in `pattern` appears in at least one target, regardless of order. See [Select a tokenizer for your use case](#tokenizers).

### Returns

`search` and `isearch` return a `BOOLEAN` value with three-valued logic:

- `true` if at least one non-null target matches.
- `null` if no non-null target matches but at least one target is `null`.
- `false` if all targets are non-null and none match.

### Examples

These examples show common `search` and `isearch` queries:

```sql
-- Case-insensitive substring search across one column.
SELECT * FROM logs
WHERE isearch(message, 'connection refused');

-- Case-sensitive substring search across multiple columns.
SELECT * FROM logs
WHERE search(message, error_detail, '550e8400-e29b-41d4-a716-446655440000');

-- Word search: matches rows containing all three words, in any order.
SELECT * FROM audit_logs
WHERE search(message, 'user admin login', mode => 'word');
```
