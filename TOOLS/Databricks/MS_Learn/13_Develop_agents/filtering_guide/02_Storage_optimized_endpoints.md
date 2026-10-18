---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/filtering_guide/02_Storage_optimized_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search filtering guide - Storage-optimized endpoints

[← Standard endpoints](<01_Standard_endpoints.md>) · [overview ↑](<_index.md>) · section 2/2 of [AI Search filtering guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Filter Databricks AI Search queries by column: dictionary syntax for standard endpoints and SQL-like filter strings for storage-optimized endpoints, with examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide](https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Storage-optimized endpoints accept a SQL-like filter string passed to `similarity_search()` through the `filters` parameter. This section summarizes the supported operators and known limitations.

### Quick reference

**String columns**

| Operator | Syntax | Example |
| --- | --- | --- |
| Exact match | `col = 'val'` | `make = 'Toyota'` |
| Negation | `col != 'val'` | `make != 'Ford'` |
| OR (multiple values) | `col IN ('v1','v2')` | `make IN ('Toyota','Honda')` |
| Wildcard pattern | `col LIKE 'pat%'` | `color LIKE 'bl%'` |
| Hyphenated values | `col = 'val-ue'` | `model = 'F-150'` |
| JSON substring match | `col LIKE '%"k":v%'` | `specs LIKE '%"hp":4%'` |

**Numeric columns (`INT`, `DOUBLE`)**

| Operator | Syntax | Example |
| --- | --- | --- |
| Greater than | `col > n` | `price > 40000` |
| Less than or equal | `col <= n` | `price <= 25000` |
| Greater than or equal | `col >= n` | `rating >= 4.7` |
| Integer match | `col = n` | `year = 2024` |
| Range | `col >= a AND col <= b` | `price >= 30000 AND price <= 55000` |

**Boolean columns**

| Operator | Syntax | Example |
| --- | --- | --- |
| Boolean true | `col IS TRUE` | `in_stock IS TRUE` |

**Array columns**

Array filtering is not supported on storage-optimized endpoints. `ARRAY_CONTAINS` raises a `BadRequest: Syntax error`. As a workaround, concatenate array values into a string column and use `LIKE`. For example:

- `"body_type LIKE '%sedan%'"`
- `"body_type LIKE '%hybrid%' OR body_type LIKE '%electric%'"`

**Timestamp columns (native `TIMESTAMP`)**

| Operator | Syntax | Example |
| --- | --- | --- |
| After date | `col > TO_TIMESTAMP('ISO8601')` | `listed_at > TO_TIMESTAMP('2024-03-01T00:00:00')` |
| Range | Combine with `AND` | `listed_at >= TO_TIMESTAMP('2024-01-01T00:00:00') AND listed_at < TO_TIMESTAMP('2024-04-01T00:00:00')` |

**Combined filters**

| Pattern | Syntax | Example |
| --- | --- | --- |
| String + numeric | `A AND B` | `make = 'BMW' AND price > 60000` |
| Numeric + numeric | `A AND B` | `price > 50000 AND rating >= 4.7` |
| String + numeric + `IN` | `A AND B AND C` | `make IN ('Tesla', 'Toyota') AND price <= 55000 AND year >= 2022` |
| `OR` across fields | `A OR (B AND C)` | `make = 'Tesla' OR (make = 'BMW' AND price > 60000)` |
| Timestamp + numeric + string | `A AND B AND C` | `listed_at >= TO_TIMESTAMP('2024-01-01T00:00:00') AND price < 40000 AND make = 'Toyota'` |

### Limitations

| Limitation | Detail | Workaround |
| --- | --- | --- |
| `ARRAY<struct>` not supported | Creating an index with `ARRAY<struct>` columns raises `BadRequest: Invalid column type in schema.` Supported field types include `array<float>`, `array<tinyint>`, `array<double>`, `timestamp`, `tinyint`, `float`, `smallint`, `array<date>`, `string`, `array<boolean>`, `array<smallint>`, `double`, `boolean`, `date`, `int`, `array<string>`, `array<bigint>`, `array<timestamp>`, `bigint`, and `array<int>`. | Unflatten the struct into a string column for indexing and filtering. |
| `ARRAY_CONTAINS` not supported | `ARRAY_CONTAINS(col, 'val')` raises `BadRequest: Syntax error`. Array filtering is not supported in storage-optimized filter strings. | Concatenate array values into a string column and use `LIKE`. |
| `BETWEEN` not supported | Using `BETWEEN` raises `BadRequest: no viable alternative at input 'priceBETWEEN'`. | Use `price >= a AND price <= b`. |
| Bare timestamp strings cause type mismatch | `listed_at > '2024-03-01T00:00:00'` raises `BadRequest: Cannot compare timestamp[us] with STRING_LITERAL`. | Wrap the value with `TO_TIMESTAMP()`, for example `listed_at > TO_TIMESTAMP('2024-03-01T00:00:00')`. The column must be a native `TIMESTAMP` type. |
| JSON numeric filtering not supported | SQL functions like `CAST(get_json_object(specs, '$.hp') AS INT) > 300` raise `BadRequest: Syntax error`. Expression-based filters are not supported in storage-optimized filter strings. | Pre-extract JSON fields into top-level columns at index creation time, or use `LIKE` pattern matching (for example, `specs LIKE '%"hp":4%' OR specs LIKE '%"hp":5%'` to approximate hp values of 400-599). |
| Post-filtering (overfetch) | Results are ranked by relevance first, then filtered. Most cases are handled automatically, but in rare scenarios (mainly `LIKE '%...%'` filters on more than 40 indexes with low `num_results`) matching documents with low relevance scores might not appear even if they satisfy the filter. | Increase `num_results` to widen the candidate pool. |

## Example notebooks

#### Standard endpoint setup and filtering notebook

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/vector-search-filtering-std.html)

#### Storage-optimized endpoint setup and filtering notebook

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/vector-search-filtering-so.html)
