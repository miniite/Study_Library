---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/variant/06_Variant_null_rules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query variant data - Variant null rules

[← Variant type casting rules](<05_Variant_type_casting_rules.md>) · [overview ↑](<_index.md>) · section 6/6 of [Query variant data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to query semi-structured data stored as VARIANT with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `is_variant_null` function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/is_variant_null) or [Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.is_variant_null.html)) to determine if the variant value is a variant null.

### Python

```python
data = [
    ('null',),
    (None,),
    ('{"field_a" : 1, "field_b" : 2}',)
]

df = spark.createDataFrame(data, ["null_data"])
df.select(parse_json(col("null_data")).alias("v")).select(is_variant_null(col("v"))).display()
```

```
+------------------+
|is_variant_null(v)|
+------------------+
|              true|
+------------------+
|             false|
+------------------+
|             false|
+------------------+
```

### SQL

Variants can contain two kinds of nulls:

- **SQL `NULL`**: SQL `NULL`s indicate that the value is missing. These are the same `NULL`s as when dealing with structured data.
- **Variant `NULL`**: Variant `NULL`s indicate that the variant explicitly contains a `NULL` value. These are not the same as SQL `NULL`s, because the `NULL` value is stored in the data.

```sql
SELECT
  is_variant_null(parse_json(NULL)) AS sql_null,
  is_variant_null(parse_json('null')) AS variant_null,
  is_variant_null(parse_json('{ "field_a": null }'):field_a) AS variant_null_value,
  is_variant_null(parse_json('{ "field_a": null }'):missing) AS missing_sql_value_null
```

```
+--------+------------+------------------+----------------------+
|sql_null|variant_null|variant_null_value|missing_sql_value_null|
+--------+------------+------------------+----------------------+
|   false|        true|              true|                 false|
+--------+------------+------------------+----------------------+
```

## Additional resources

- [How is variant different than JSON strings?](<../variant_json_diff.md>): For a comparison of `VARIANT` and JSON strings, including migration guidance for users moving from JSON string storage.
- [Variant type support for Apache Iceberg and Delta Lake](<../../21_Tables/variant.md>): For the full list of `VARIANT` limitations and Delta-specific behaviors.
