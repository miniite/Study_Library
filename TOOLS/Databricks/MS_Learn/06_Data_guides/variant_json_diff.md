---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/variant_json_diff"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant-json-diff"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How is variant different than JSON strings?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant-json-diff)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the behavioral differences between variant and working with JSON strings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant-json-diff](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant-json-diff); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the behavior changes and differences in syntax and semantics when working with the variant data type. This article assumes that you are familiar with working with JSON string data on Azure Databricks. For users new to Azure Databricks, you should use variant over JSON strings whenever storing semi-structured data that requires flexibility for changing or unknown schema. See [Model semi-structured data](<semi_structured.md>).

In Databricks Runtime 15.3 and above, you can use the variant data type to encode and query semi-structured data. Databricks recommends variant as a replacement for storing semi-structured data using JSON strings. The improved read and write performance for variant allows it to replace native Spark complex types such as structs and arrays in some use cases.

## How do you query variant data?

Variant data uses the same operators to query fields, subfields, and array elements.

To query a field, use `:`. For example, `column_name:field_name`.

To query a subfield, use `.`. For example, `column_name:field_name.subfield_name`.

To query an array element, use `[n]` where `n` is the integer index value of the element. For example, to query the first value in an array, `column_name:array_name[0]`.

The following differences might break existing queries when upgrading from JSON strings to variant:

- All variant path elements are matched in a case-sensitive way. JSON strings are case-insensitive. This means that for variant, `column_name:FIELD_NAME` and `column_name:field_name` look for different fields in the stored data.
- The `[*]` syntax is not support for identifying or unpacking all elements in an array.
- Variant encodes `NULL` values differently than JSON strings. See [Variant null rules](<variant/_index.md>).
- Variant columns have limitations for some operations. See [Limitations](<../21_Tables/variant.md#limitations>).

## Convert JSON strings to and from variant

In Databricks Runtime 15.3 and above, the `to_json` function has additional functionality to cast `VARIANT` types to JSON strings. Options are ignored when converting `VARIANT` to JSON string. See [to\_json](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_json).

The `parse_json` function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_json) or [Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.parse_json.html)) transforms a JSON string to `VARIANT` type. While `parse_json(json_string_column)` is the logical inverse of `to_json(variant_column)`, the following conversion rules describe why it is not the exact inverse:

- Whitespace is not perfectly preserved.
- Ordering of keys is arbitrary.
- Trailing zeros in numbers might be truncated.

### SQL

```sql
SELECT parse_json('{"key": 1, "data": [2, 3, "str"]}');
```

### Python

```python
spark.range(1).select(parse_json(lit('{"key": 1, "data": [2, 3, "str"]}'))).display()
```

The `parse_json` function returns an error if the JSON string is malformed, exceeds the variant size limit, or is invalid. Use the `try_parse_json` function ([SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_parse_json) or [Python](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.try_parse_json.html)) to instead return a `NULL` when an error in parsing occurs.

### SQL

```sql
SELECT try_parse_json('{"a" : invalid, "b" : 2}');
```

### Python

```python
spark.range(1).select(try_parse_json(lit('{"a" : invalid, "b" : 2}'))).display()
```

## What are the SQL functions for working with variants?

Apache Spark SQL functions available in Databricks Runtime 15.3 and above provide methods for interacting with variant data. The following table includes the new function, the corresponding JSON string function, and notes on differences in behavior.

Variants handle casting and `NULL`s differently than JSON strings. See [Variant type casting rules](<variant/_index.md>) and [Variant null rules](<variant/_index.md>).

Note

To use these functions with PySpark DataFrames, import them from `pyspark.sql.functions`.

| Variant function | JSON string function | Notes |
| --- | --- | --- |
| [variant\_get](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_get) | [cast](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/cast) and [get\_json\_object](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/get_json_object) | Takes an expression, path, and type. Follows all rules for variants paths, casting, and nulls. |
| [try\_variant\_get](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_variant_get) | [try\_cast](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_cast) and [get\_json\_object](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/get_json_object) | Takes an expression, path, and type. Follows all rules for variants paths, casting, and nulls. |
| [is\_variant\_null](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/is_variant_null) | [is null](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/isnullop) | Checks whether the expression is storing a `VARIANT` encoded `NULL`. Use `is null` to check if the input expression is `NULL`. |
| [schema\_of\_variant](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_variant) | [schema\_of\_json](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_json) | When determining the schema for an `ARRAY<elementType>`, the `elementType` might be inferred as `VARIANT` if there are conflicting types found in the data. |
| [schema\_of\_variant\_agg](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_variant_agg) | [schema\_of\_json\_agg](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_json_agg) | When no least common type is identified, the type is derived as `VARIANT`. |
| [variant\_explode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_explode) | [explode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/explode) | Outputs `pos`, `key`, and `value` columns. When exploding an array, the output key is always null. |
| [variant\_explode\_outer](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_explode_outer) | [explode\_outer](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/explode_outer) | Outputs `pos`, `key`, and `value` columns. When exploding an array, the output key is always null. |
