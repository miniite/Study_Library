---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/variant/04_Flatten_variant_objects_and_arrays"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query variant data - Flatten variant objects and arrays

[← Return the schema of a variant](<03_Return_the_schema_of_a_variant.md>) · [Variant type casting rules →](<05_Variant_type_casting_rules.md>) · section 4/6 of [Query variant data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to query semi-structured data stored as VARIANT with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `variant_explode` table-valued generator function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_explode) or [Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.tvf.TableValuedFunction.variant_explode.html)) can be used to flatten variant arrays and objects.

### Python

Use the [table-valued function (TVF) DataFrame API](https://www.databricks.com/blog/introducing-dataframe-api-table-valued-functions) to expand a variant into multiple rows:

```python
spark.tvf.variant_explode(parse_json(lit(store_data))).display()
```

```python
# To explode a nested field, first create a DataFrame with just the field
df_store_col = df_variant.select(variant_get(col("raw"), "$.store", "variant").alias("store"))

# Perform the explode with a lateral join and the outer function to return the new exploded DataFrame
df_store_exploded_lj = df_store_col.lateralJoin(spark.tvf.variant_explode(col("store").outer()))
df_store_exploded = df_store_exploded_lj.drop("store")
df_store_exploded.display()
```

### SQL

Because `variant_explode` is a generator function, you use it as part of the `FROM` clause rather than in the `SELECT` list, as in the following examples:

```sql
SELECT key, value
  FROM store_data,
  LATERAL variant_explode(store_data.raw);
```

```sql
SELECT pos, value
  FROM store_data,
  LATERAL variant_explode(store_data.raw:store.basket[0]);
```
