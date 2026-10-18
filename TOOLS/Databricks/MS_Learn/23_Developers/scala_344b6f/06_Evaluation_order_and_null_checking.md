---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f/06_Evaluation_order_and_null_checking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs - Evaluation order and null checking

[← Register a Java UDF from a JAR](<05_Register_a_Java_UDF_from_a_JAR.md>) · [overview ↑](<_index.md>) · section 6/6 of [Session-scoped Scala and Java UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Spark SQL (including SQL and the DataFrame and Dataset APIs) does not guarantee the order of subexpression evaluation. Spark does not evaluate the inputs of an operator or function left-to-right. Logical `AND` and `OR` expressions do not have left-to-right short-circuiting semantics.

Do not rely on the side effects or evaluation order of Boolean expressions, or the order of `WHERE` and `HAVING` clauses. The query optimizer can reorder these expressions and clauses. If a UDF relies on short-circuiting semantics for null checking, Spark does not guarantee that the null check runs before the UDF. For example:

```scala
spark.udf.register("strlen", (s: String) => s.length)
spark.sql("select s from test1 where s is not null and strlen(s) > 1") // no guarantee
```

This `WHERE` clause does not guarantee that Spark invokes the `strlen` UDF after it filters out nulls.

To handle null checking, Databricks recommends either of the following:

- Make the UDF itself null-aware and do null checking inside the UDF
- Use `IF` or `CASE WHEN` expressions to do the null check and invoke the UDF in a conditional branch

```scala
spark.udf.register("strlen_nullsafe", (s: String) => if (s != null) s.length else -1)
spark.sql("select s from test1 where s is not null and strlen_nullsafe(s) > 1") // ok
spark.sql("select s from test1 where if(s is not null, strlen(s), null) > 1")   // ok
```

## Typed Dataset APIs

Note

This feature is supported on Unity Catalog-enabled clusters with standard access mode in Databricks Runtime 15.4 and above.

Use typed Dataset APIs to run transformations such as map, filter, and aggregations on Datasets with a user-defined function.

The following example uses the `map()` API to modify a number in a result column to a prefixed string:

```scala
spark.range(3).map(f => s"row-$f").show()
```

This example uses `map()`, but the same pattern applies to other typed Dataset APIs such as `filter()`, `mapPartitions()`, `foreach()`, `foreachPartition()`, `reduce()`, and `flatMap()`.

## Scala UDF features and Databricks Runtime compatibility

The following features require minimum Databricks Runtime versions on Unity Catalog-enabled clusters in standard (shared) access mode.

| Feature | Minimum Databricks Runtime version |
| --- | --- |
| Scalar UDFs | Databricks Runtime 14.2 |
| `Dataset.map`, `Dataset.mapPartitions`, `Dataset.filter`, `Dataset.reduce`, `Dataset.flatMap` | Databricks Runtime 15.4 |
| `KeyValueGroupedDataset.flatMapGroups`, `KeyValueGroupedDataset.mapGroups` | Databricks Runtime 15.4 |
| (Streaming) `foreachWriter Sink` | Databricks Runtime 15.4 |
| (Streaming) `foreachBatch` | Databricks Runtime 16.1 |
| (Streaming) `KeyValueGroupedDataset.flatMapGroupsWithState` | Databricks Runtime 16.2 |
| `spark.udf.registerJavaFunction` (Java UDF from a JAR) | Databricks Runtime 18 LTS |
