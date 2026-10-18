---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/variant/05_Variant_type_casting_rules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query variant data - Variant type casting rules

[← Flatten variant objects and arrays](<04_Flatten_variant_objects_and_arrays.md>) · [Variant null rules →](<06_Variant_null_rules.md>) · section 5/6 of [Query variant data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to query semi-structured data stored as VARIANT with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can store arrays and scalars using `VARIANT` type. When trying to cast variant types to other types, normal casting rules apply for individual values and fields, with the following additional rules.

Note

`variant_get` and `try_variant_get` take type arguments and follow these casting rules.

| Source type | Behavior |
| --- | --- |
| `VOID` | The result is a `NULL` of type `VARIANT`. |
| `ARRAY<elementType>` | The `elementType` must be a type that can be cast to `VARIANT`. |

When inferring type with `schema_of_variant` or `schema_of_variant_agg`, functions fall back to `VARIANT` type rather than `STRING` type when conflicting types are present that can't be resolved.

### Python

Use the `try_variant_get` function ([Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.try_variant_get.html)) to cast:

```python
# price is returned as a double, not a string
df_variant.select(try_variant_get(col("raw"), "$.store.bicycle.price", "double").alias("price"))
```

```
+------------------+
| price            |
+------------------+
| 19.95            |
+------------------+
```

### SQL

Use the `try_variant_get` function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_variant_get)) to cast:

```sql
-- price is returned as a double, not a string
SELECT try_variant_get(raw, '$.store.bicycle.price', 'double') as price FROM store_data
```

```
+------------------+
| price            |
+------------------+
| 19.95            |
+------------------+
```

You can also use `::` or `cast` to cast values to supported data types:

```sql
-- cast into more complex types
SELECT cast(raw:store.bicycle AS STRUCT<price DOUBLE, color STRING>) bicycle FROM store_data;
-- `::` also supported
SELECT raw:store.bicycle::STRUCT<price DOUBLE, color STRING> bicycle FROM store_data;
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

Also use the `try_variant_get` function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_variant_get) or [Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.try_variant_get.html)) to handle cast failures:

### Python

```python
spark.range(1).select(parse_json(lit('{"a" : "c", "b" : 2}')).alias("v")).select(try_variant_get(col('v'), '$.a', 'boolean')).display()
```

### SQL

```sql
SELECT try_variant_get(
  parse_json('{"a" : "c", "b" : 2}'),
  '$.a',
  'boolean'
)
```
