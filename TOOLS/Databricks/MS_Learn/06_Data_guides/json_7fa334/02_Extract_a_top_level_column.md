---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/json_7fa334/02_Extract_a_top_level_column"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query JSON strings - Extract a top-level column

[← Create a table with highly nested data](<01_Create_a_table_with_highly_nested.md>) · [Extract values from arrays →](<03_Extract_values_from_arrays.md>) · section 2/4 of [Query JSON strings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to easily query semi-structured JSON string data with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To extract a column, specify the name of the JSON field in your extraction path.

You can provide column names within brackets. Columns referenced inside brackets are
matched case *sensitively*. The column name is also referenced case insensitively.

```sql
SELECT raw:owner, RAW:owner FROM store_data
```

```
+-------+-------+
| owner | owner |
+-------+-------+
| amy   | amy   |
+-------+-------+
```

```sql
-- References are case sensitive when you use brackets
SELECT raw:OWNER case_insensitive, raw:['OWNER'] case_sensitive FROM store_data
```

```
+------------------+----------------+
| case_insensitive | case_sensitive |
+------------------+----------------+
| amy              | null           |
+------------------+----------------+
```

Use backticks to escape spaces and special characters. The field names are matched case *insensitively*.

```sql
-- Use backticks to escape special characters. References are case insensitive when you use backticks.
-- Use brackets to make them case sensitive.
SELECT raw:`zip code`, raw:`Zip Code`, raw:['fb:testid'] FROM store_data
```

```
+----------+----------+-----------+
| zip code | Zip Code | fb:testid |
+----------+----------+-----------+
| 94025    | 94025    | 1234      |
+----------+----------+-----------+
```

Note

If a JSON record contains multiple columns that can match your extraction path due to case insensitive matching, you will receive an error asking you to use brackets. If you have matches of columns across rows, you will not receive any errors. The following will throw an error: `{"foo":"bar", "Foo":"bar"}`, and the following won't throw an error:

```
{"foo":"bar"}
{"Foo":"bar"}
```

## Extract nested fields

You specify nested fields through dot notation or using brackets. When you use brackets, columns are matched case sensitively.

```sql
-- Use dot notation
SELECT raw:store.bicycle FROM store_data
-- the column returned is a string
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
-- Use brackets
SELECT raw:store['bicycle'], raw:store['BICYCLE'] FROM store_data
```

```
+------------------+---------+
| bicycle          | BICYCLE |
+------------------+---------+
| {                | null    |
|   "price":19.95, |         |
|   "color":"red"  |         |
| }                |         |
+------------------+---------+
```
