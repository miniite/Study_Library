---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Limitations

[← OpenSharing](<07_OpenSharing.md>) · [overview ↑](<_index.md>) · section 8/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Apache Iceberg Compatibility

Apache Iceberg doesn't support all type changes covered by type widening. See [Iceberg Schema Evolution](https://iceberg.apache.org/spec/#schema-evolution).

Unsupported type changes include the following:

- `byte`, `short`, `int`, `long` to `decimal` or `double`
- decimal scale increase
- `date` to `timestampNTZ`

When you enable Iceberg reads on a Delta Lake table, applying one of the preceding type changes results in an error. See [Read Delta Lake tables with Iceberg clients](<../iceberg_reads/_index.md>).

If you apply one of these unsupported type changes to a Delta Lake table, you have two options:

- Regenerate Iceberg metadata: Use the following command to regenerate Iceberg metadata without the type widening table feature:

  ```sql
  ALTER TABLE <table-name> SET TBLPROPERTIES ('delta.universalFormat.config.icebergCompatVersion' = '<version>')
  ```

  This allows you to maintain compatibility with Iceberg reads after applying incompatible type changes.
- Drop the type widening table feature: See  [Disable the type widening table feature](#drop).

### Type-dependent functions

Some SQL functions return results that depend on the input data type. For example, [`hash` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/hash) returns different hash values for the same logical value if the argument type is different: `hash(1::INT)` returns a different result than `hash(1::BIGINT)`.

Other type dependent functions are: [`xxhash64`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/xxhash64), [`bit_get`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bit_get), [`bit_reverse`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bit_reverse), [`typeof`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/typeof).

For stable results in queries that use these functions, you must explicitly cast values to the desired type:

#### Python

```python
spark.read.table("table_name") \
  .selectExpr("hash(CAST(column_name AS BIGINT))")
```

#### Scala

```scala
spark.read.table("main.johan_lasperas.dlt_type_widening_bronze2")
  .selectExpr("hash(CAST(a AS BIGINT))")
```

#### SQL

```sql
-- Use explicit casting for stable hash values
SELECT hash(CAST(column_name AS BIGINT)) FROM table_name
```

### Unsupported features

- You can't set a schema tracking location using SQL when streaming from a Delta Lake table with a type change.
- You cannot share a table with type widening enabled to non-Databricks consumers using OpenSharing.
