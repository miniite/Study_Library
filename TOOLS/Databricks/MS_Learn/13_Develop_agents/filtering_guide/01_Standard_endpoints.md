---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/filtering_guide/01_Standard_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search filtering guide - Standard endpoints

[← overview](<_index.md>) · [Storage-optimized endpoints →](<02_Storage_optimized_endpoints.md>) · section 1/2 of [AI Search filtering guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Filter Databricks AI Search queries by column: dictionary syntax for standard endpoints and SQL-like filter strings for storage-optimized endpoints, with examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide](https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Standard endpoints accept a Python dictionary passed to `similarity_search()` through the `filters` parameter. The key encodes both the column name and the operator (for example, `{"price >": 40000}`), and multiple keys in the same dict are combined with `AND` logic. This section summarizes the supported operators and known limitations.

### Quick reference

**String columns**

| Operator | Syntax | Example |
| --- | --- | --- |
| Exact match | `{"col": "val"}` | `{"make": "Toyota"}` |
| Negation | `{"col NOT": "val"}` | `{"make NOT": "Ford"}` |
| OR (multiple values) | `{"col": ["v1","v2"]}` | `{"make": ["Toyota","Honda"]}` |
| Token-based `LIKE` | `{"col LIKE": "token"}` | `{"color LIKE": "red"}` |
| Hyphenated values | `{"col": "F-150"}` | `{"model": "F-150"}` |
| JSON pattern `LIKE` | `[{"col LIKE": "%pattern%"}, {"col2 op": n}]` | `[{"specs LIKE": '%"drivetrain":"AWD"%'}, {"price <": 50000}]` |

**Numeric columns (`INT`, `DOUBLE`)**

| Operator | Syntax | Example |
| --- | --- | --- |
| Greater than | `{"col >": n}` | `{"price >": 40000}` |
| Less than or equal | `{"col <=": n}` | `{"price <=": 55000}` |
| Greater than or equal | `{"col >=": n}` | `{"rating >=": 4.5}` |
| Integer match | `{"col": n}` | `{"year": 2024}` |
| Range | Two keys in dict | `{"price >=": 30000, "price <=": 55000}` |

**Boolean columns**

| Operator | Syntax | Example |
| --- | --- | --- |
| Match true | `{"col": true}` | `{"in_stock": true}` |
| Match false | `{"col": false}` | `{"in_stock": false}` |

**Array columns**

Standard endpoints support primitive `ARRAY` types: `ARRAY<STRING>`, `ARRAY<INT>`, `ARRAY<BIGINT>`, `ARRAY<SMALLINT>`, `ARRAY<TINYINT>`, `ARRAY<FLOAT>`, `ARRAY<DOUBLE>`, `ARRAY<BOOLEAN>`, `ARRAY<DATE>`, and `ARRAY<TIMESTAMP>`. `ARRAY<STRUCT>` is not supported.

| Operator | Syntax | Example |
| --- | --- | --- |
| Contains a value | `{"col": "val"}` | `{"body_type": "sedan"}` |
| Contains any value (OR) | `{"col": ["v1","v2"]}` | `{"body_type": ["hybrid","electric"]}` |
| AND with another column | `{"col": ["v1","v2"], "col2": "val"}` | `{"body_type": ["hybrid", "electric"], "make": "BMW"}` |

**Timestamp columns (native `TIMESTAMP` or `DATE`)**

| Operator | Syntax | Example |
| --- | --- | --- |
| After | `{"col >": "ISO8601Z"}` | `{"listed_at >": "2024-01-01T00:00:00Z"}` |
| Exact timestamp match | `{"col": "ISO8601Z"}` | `{"listed_at": "2024-01-10T09:15:00Z"}` |
| Negation | `{"col NOT": "ISO8601Z"}` | `{"listed_at NOT": "2024-01-10T09:15:00Z"}` |
| Range | Two keys in dict | `{"listed_at >=": "2024-01-01T00:00:00Z", "listed_at <": "2024-04-01T00:00:00Z"}` |

**Combined filters**

Multiple keys in a single dict are combined with `AND` logic. Use the `{"col1 OR col2 op": [v1, v2]}` syntax for `OR` across different fields.

| Pattern | Syntax | Example |
| --- | --- | --- |
| String + numeric | Multiple keys | `{"make": "BMW", "price >": 60000}` |
| Numeric + numeric | Multiple keys | `{"price >": 50000, "rating >=": 4.7}` |
| String + numeric + array | Multiple keys | `{"make": ["Tesla", "Toyota"], "price <=": 55000, "body_type": "electric"}` |
| String + array + numeric | Multiple keys | `{"body_type": ["hybrid", "electric"], "price <": 70000, "year": 2024}` |
| String + numeric + timestamp | Multiple keys | `{"make": "Toyota", "price <=": 40000, "listed_at >=": "2024-01-01T00:00:00Z"}` |
| `OR` across fields | Combined key | `{"make OR price <=": ["Tesla", 30000]}` |
| JSON `LIKE` + numeric | List of dicts | `[{"specs LIKE": '%"drivetrain":"AWD"%'}, {"price <": 50000}]` |
| `AND` on the same field | List of dicts | `[{"make_model_year LIKE": "%Tesla%"}, {"make_model_year LIKE": "%2024%"}]` |

### Limitations

| Limitation | Detail | Workaround |
| --- | --- | --- |
| `ARRAY<struct>` not supported | Creating an index with `ARRAY<struct>` columns raises `BadRequest: Invalid column type in schema.` Supported field types include `array<float>`, `array<tinyint>`, `array<double>`, `timestamp`, `tinyint`, `float`, `smallint`, `array<date>`, `string`, `array<boolean>`, `array<smallint>`, `double`, `boolean`, `date`, `int`, `array<string>`, `array<bigint>`, `array<timestamp>`, `bigint`, and `array<int>`. | Unflatten the struct into a string column for indexing and filtering. |
| `LIKE` is token-based only | Matches whole whitespace-separated tokens, not SQL wildcard patterns (`%`, `_`). | Use a storage-optimized endpoint for wildcard `LIKE`. |
| `STRING` date columns not supported | Using `>`, `<`, `>=`, or `<=` on `STRING` columns raises `BadRequest: Please use a numeric value`. | Use a native `TIMESTAMP` column with ISO 8601 values, or store dates as epoch milliseconds. |
| `BETWEEN` not supported | There is no `BETWEEN` operator. | Use two keys in the dict, for example `{"price >=": 30000, "price <=": 55000}`. |
| No SQL functions in filters | Functions like `to_timestamp()` are not supported in dict filters. | Use a storage-optimized endpoint with a SQL filter string. For timestamps, store as epoch milliseconds. |
| JSON numeric filtering not supported | Standard endpoints cannot extract or cast nested JSON values (for example, `specs.hp >`, `CAST()`, or `get_json_object()`). | Use `LIKE` patterns on the JSON string, or pre-extract the value as a top-level `INT` column. |
| Duplicate dict keys silently dropped | Python keeps only the last value for duplicate keys in a dict. For example, `{"make_model_year LIKE": "%Tesla%", "make_model_year LIKE": "%2024%"}` only applies the second filter. | Use a list of dicts: `[{"make_model_year LIKE": "%Tesla%"}, {"make_model_year LIKE": "%2024%"}]`. |
