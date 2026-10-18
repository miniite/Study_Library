---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/json_7fa334/03_Extract_values_from_arrays"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query JSON strings - Extract values from arrays

[← Extract a top-level column](<02_Extract_a_top_level_column.md>) · [Cast values →](<04_Cast_values.md>) · section 3/4 of [Query JSON strings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to easily query semi-structured JSON string data with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You index elements in arrays with brackets. Indices are 0-based. You can use an asterisk (`*`) followed by dot or bracket notation to extract subfields from all elements in an array.

Note

The `[*]` syntax is only valid inside a [JSON path expression](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-json-path-expression), following the [`:` operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/colonsign) on a JSON string column. It is not supported for:

- Native `ARRAY` columns. Applying `[*]` to an array column returns the error `[INVALID_USAGE_OF_STAR_OR_REGEX]`. To extract a field from every element of an array of structs, use `array_column.field_name`, [transform](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/transform), or [explode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/explode) instead.
- `VARIANT` columns. See [How do you query variant data?](<../variant_json_diff.md#query>).

```sql
-- Index elements
SELECT raw:store.fruit[0], raw:store.fruit[1] FROM store_data
```

```
+------------------+-----------------+
| fruit            | fruit           |
+------------------+-----------------+
| {                | {               |
|   "weight":8,    |   "weight":9,   |
|   "type":"apple" |   "type":"pear" |
| }                | }               |
+------------------+-----------------+
```

```sql
-- Extract subfields from arrays
SELECT raw:store.book[*].isbn FROM store_data
```

```
+--------------------+
| isbn               |
+--------------------+
| [                  |
|   null,            |
|   "0-553-21311-3", |
|   "0-395-19395-8"  |
| ]                  |
+--------------------+
```

```sql
-- Access arrays within arrays or structs within arrays
SELECT
    raw:store.basket[*],
    raw:store.basket[*][0] first_of_baskets,
    raw:store.basket[0][*] first_basket,
    raw:store.basket[*][*] all_elements_flattened,
    raw:store.basket[0][2].b subfield
FROM store_data
```

```
+----------------------------+------------------+---------------------+---------------------------------+----------+
| basket                     | first_of_baskets | first_basket        | all_elements_flattened          | subfield |
+----------------------------+------------------+---------------------+---------------------------------+----------+
| [                          | [                | [                   | [1,2,{"b":"y","a":"x"},3,4,5,6] | y        |
|   [1,2,{"b":"y","a":"x"}], |   1,             |   1,                |                                 |          |
|   [3,4],                   |   3,             |   2,                |                                 |          |
|   [5,6]                    |   5              |   {"b":"y","a":"x"} |                                 |          |
| ]                          | ]                | ]                   |                                 |          |
+----------------------------+------------------+---------------------+---------------------------------+----------+
```
