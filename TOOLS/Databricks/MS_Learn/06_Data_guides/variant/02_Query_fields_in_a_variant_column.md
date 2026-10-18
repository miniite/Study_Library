---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/variant/02_Query_fields_in_a_variant_column"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query variant data - Query fields in a variant column

[← Create a table with a variant column](<01_Create_a_table_with_a_variant_colu.md>) · [Return the schema of a variant →](<03_Return_the_schema_of_a_variant.md>) · section 2/6 of [Query variant data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to query semi-structured data stored as VARIANT with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To extract fields from a variant column, use the `variant_get` function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_get) or [Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.variant_get.html)) specifying the name of the JSON field in your extraction path. Field names are always case sensitive.

### Python

```python
# Extract a top-level field
df_variant.select(variant_get(col("raw"), "$.owner", "string")).display()
```

### SQL

```sql
-- Extract a top-level field
SELECT variant_get(store_data.raw, '$.owner') AS owner FROM store_data
```

You can also use SQL syntax to query fields in a variant column. See [SQL shorthand for variant\_get](#sql-syntax).

### SQL shorthand for variant\_get

The SQL syntax for querying JSON strings and other complex data types on Azure Databricks applies to `VARIANT` data, including the following:

- Use `:` to select top level fields.
- Use `.` or `[<key>]` to select nested fields with named keys.
- Use `[<index>]` to select values from arrays.

```sql
SELECT raw:owner FROM store_data
```

```
+-------+
| owner |
+-------+
| "amy" |
+-------+
```

```sql
-- Enclose a field name that contains special characters in single quotes inside square brackets.
SELECT raw:['zip code'], raw:['fb:testid'] FROM store_data
```

```
+----------+-----------+
| zip code | fb:testid |
+----------+-----------+
| "94025"  | "1234"    |
+----------+-----------+
```

The `['<field>']` syntax escapes any special character in a field name, including spaces, periods (`.`), colons (`:`), and square brackets (`[ ]`). Azure Databricks recommends this syntax for every field name that contains a special character. For example, use `raw:['zip.code']` to select a field named `zip.code`, or `raw:['A[1]']` to select a field named `A[1]`.

Backticks also escape field names that contain spaces or colons, but they do not escape periods or square brackets. A field name that contains a period or square brackets returns `NULL` when escaped with backticks, so use the `['<field>']` syntax for those names.

To extract fields that contain special characters in PySpark, use the same bracket syntax in the `variant_get` extraction path:

```python
# Escape special characters in the extraction path
df_variant.select(variant_get(col("raw"), "$['zip.code']", "string"))
df_variant.select(variant_get(col("raw"), "$['A[1]']", "string"))
```

### Extract variant nested fields

To extract nested fields from a variant column, specify them using dot notation or brackets. Field names are always case sensitive.

#### Python

```python
# Use dot notation
df_variant.select(variant_get(col("raw"), "$.store.bicycle", "string")).display()
```

```python
# Use brackets
df_variant.select(variant_get(col("raw"), "$.store['bicycle']", "string")).display()
```

If a path cannot be found, the result is `null` of type `VariantVal`.

#### SQL

```sql
-- Use dot notation
SELECT raw:store.bicycle FROM store_data
```

```sql
-- Use brackets
SELECT raw:store['bicycle'] FROM store_data
```

If a path cannot be found, the result is `NULL` of type `VARIANT`.

```
+-----------------+
| bicycle         |
+-----------------+
| {               |
| "color":"red",  |
| "price":19.95   |
| }               |
+-----------------+
```

### Extract values from variant arrays

To extract elements from arrays, index with brackets. Indices are 0-based.

#### Python

```python
# Index elements
df_variant.select((variant_get(col("raw"), "$.store.fruit[0]", "string")),(variant_get(col("raw"), "$.store.fruit[1]", "string"))).display()
```

#### SQL

```sql
-- Index elements
SELECT raw:store.fruit[0], raw:store.fruit[1] FROM store_data
```

```
+-------------------+------------------+
| fruit             | fruit            |
+-------------------+------------------+
| {                 | {                |
|   "type":"apple", |   "type":"pear", |
|   "weight":8      |   "weight":9     |
| }                 | }                |
+-------------------+------------------+
```

If the path cannot be found, or if the array-index is out of bounds, the result is null.

### Working with variants in Python

You can extract variants from Spark DataFrames into Python as `VariantVal` and work with them individually using the `toPython` and `toJson` methods.

```python
# toPython
data = [
    ('{"name": "Alice", "age": 25}',),
    ('["person", "electronic"]',),
    ('1',)
]

df_person = spark.createDataFrame(data, ["json"])

# Collect variants into a VariantVal
variants = df_person.select(parse_json(col("json")).alias("v")).collect()
```

Output the `VariantVal` as a JSON string:

```python
print(variants[0].v.toJson())
```

```
{"age":25,"name":"Alice"}
```

Convert a `VariantVal` to a Python object:

```python
# First element is a dictionary
print(variants[0].v.toPython()["age"])
```

```
25
```

```python
# Second element is a List
print(variants[1].v.toPython()[1])
```

```
electronic
```

```python
# Third element is an Integer
print(variants[2].v.toPython())
```

```
1
```

You can also construct `VariantVal` using the `VariantVal.parseJson` function.

```python
# parseJson to construct VariantVal's in Python
from pyspark.sql.types import VariantVal

variant = VariantVal.parseJson('{"a": 1}')
```

Print the variant as a JSON string:

```python
print(variant.toJson())
```

```
{"a":1}
```

Convert the variant to a Python object and print a value:

```python
print(variant.toPython()["a"])
```

```
1
```
