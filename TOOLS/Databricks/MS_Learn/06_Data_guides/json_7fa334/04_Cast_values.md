---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/json_7fa334/04_Cast_values"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query JSON strings - Cast values

[← Extract values from arrays](<03_Extract_values_from_arrays.md>) · [overview ↑](<_index.md>) · section 4/4 of [Query JSON strings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to easily query semi-structured JSON string data with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use `::` to cast values to basic data types. Use the [from\_json](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#json-functions) method to cast nested results into more complex data types, such as arrays or structs.

```sql
-- price is returned as a double, not a string
SELECT raw:store.bicycle.price::double FROM store_data
```

```
+------------------+
| price            |
+------------------+
| 19.95            |
+------------------+
```

```sql
-- use from_json to cast into more complex types
SELECT from_json(raw:store.bicycle, 'price double, color string') bicycle FROM store_data
-- the column returned is a struct containing the columns price and color
```

```
+------------------+
| bicycle          |
+------------------+
| {                |
|   "price":19.95, |
|   "color":"red"  |
| }                |
+------------------+
```

```sql
SELECT from_json(raw:store.basket[*], 'array<array<string>>') baskets FROM store_data
-- the column returned is an array of string arrays
```

```
+------------------------------------------+
| basket                                   |
+------------------------------------------+
| [                                        |
|   ["1","2","{\"b\":\"y\",\"a\":\"x\"}]", |
|   ["3","4"],                             |
|   ["5","6"]                              |
| ]                                        |
+------------------------------------------+
```

## NULL behavior

When a JSON field exists with a `null` value, you will receive a SQL `null` value for that column, not a `null` text value.

```sql
select '{"key":null}':key is null sql_null, '{"key":null}':key == 'null' text_null
```

```
+-------------+-----------+
| sql_null    | text_null |
+-------------+-----------+
| true        | null      |
+-------------+-----------+
```

## Transform nested data using Spark SQL operators

Apache Spark has a number of built-in functions for working with complex and nested data. The following notebook contains examples.

Additionally, [higher order functions](<../higher_order_functions.md>) provide many additional options when built-in Spark operators aren't available for transforming data the way you want.

#### Complex nested data notebook

[Get notebook](https://docs.databricks.com/notebooks/source/complex-nested-structured.html)
