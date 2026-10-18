---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/03_Choose_clustering_keys"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Choose clustering keys

[← Enable liquid clustering](<02_Enable_liquid_clustering.md>) · [Prioritize clustering keys with hierarchical clustering →](<04_Prioritize_clustering_keys_with_hi.md>) · section 3/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Choose clustering keys based on the columns most commonly used in query filters. The right keys significantly improve data skipping and query performance.

Tip

Databricks recommends using automatic liquid clustering to intelligently select clustering keys based on your query patterns. See [Automatic liquid clustering](#auto-liquid).

### Key selection guidelines

When you manually specify clustering keys, choose columns based on the columns most frequently used in query filters. You can define clustering keys in any order. If two columns are highly correlated, you only need to include one of them as a clustering key.

To prioritize clustering on some columns before others, use [hierarchical clustering](#hierarchical-clustering).

You can specify **up to four clustering keys**. For smaller tables (less than 10 TB), using more clustering keys can degrade performance when filtering on a single column. For example, filtering with four keys performs worse than filtering with two keys. However, as table size increases, this performance difference becomes negligible for single-column queries.

Clustering keys must be columns that have statistics collected. By default, Delta Lake tables collect statistics for the first 32 columns. See [Specify statistics columns](<../data_skipping.md#stats-cols>).

### Supported data types

Clustering supports these data types for clustering keys:

- Date
- Timestamp
- TimestampNTZ (Databricks Runtime 14.3 LTS and above)
- String
- Integer, Long, Short, Byte
- Float, Double, Decimal

You can cluster by a `StructField` using dot notation, such as `CLUSTER BY (struct_col.field)`. Nested struct fields are supported to any depth, such as `CLUSTER BY (struct_col.nested.field)`. The field's data type must be one of the supported types in the preceding list.

You can't cluster by any of the following:

- Complex types, such as `StructType`, `MapType`, or `ArrayType`
- `MapType` and `ArrayType` elements, such as `map_col['key']`, `array_col[0]`, or `map_col.key`.

### Migrating from partitioning or Z-order

Important

Databricks recommends that you use the automatic conversion with `REPLACE PARTITIONED BY WITH CLUSTER BY` command. See [Convert a partitioned table to liquid clustering](#convert-partitioned).

If you're converting an existing table, consider the following recommendations:

| Current data optimization technique | Recommendation for clustering keys |
| --- | --- |
| Hive-style partitioning | Use partition columns as clustering keys. |
| Z-order indexing | Use the `ZORDER BY` columns as clustering keys. |
| Hive-style partitioning and Z-order | Use both partition columns and `ZORDER BY` columns as clustering keys. |
| Generated columns to reduce cardinality (for example, date for a timestamp) | Use the original column as a clustering key, and don't create a generated column. |
