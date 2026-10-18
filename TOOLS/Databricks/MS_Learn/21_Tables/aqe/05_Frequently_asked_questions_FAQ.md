---
id: "TOOLS/Databricks/MS_Learn/21_Tables/aqe/05_Frequently_asked_questions_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Adaptive query execution - Frequently asked questions (FAQ)

[← Configuration](<04_Configuration.md>) · [overview ↑](<_index.md>) · section 5/5 of [Adaptive query execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Adaptive query execution (AQE) re-optimizes Spark queries at runtime in Azure Databricks, coalescing partitions, switching join strategies, and handling skew.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Why didn't AQE broadcast a small join table?

If the table is smaller than `spark.databricks.adaptive.autoBroadcastJoinThreshold` but AQE doesn't broadcast it, check these causes:

- **The join type doesn't support broadcast.** Some join types can't broadcast one side. For example, AQE can't broadcast the left side of a `LEFT OUTER JOIN`.
- **The table has many empty partitions.** Most tasks in the sort merge join finish quickly, or skew join handling optimizes the join. AQE doesn't change a sort merge join to a broadcast hash join if the percentage of non-empty partitions is lower than `spark.sql.adaptive.nonEmptyPartitionRatioForBroadcastJoin`.

### Should I still use a broadcast join hint with AQE enabled?

Yes, if you know your query well. A broadcast join that the optimizer plans before the query runs usually performs better than one that AQE plans at runtime. AQE might not switch to a broadcast join until after it shuffles both sides of the join, which is when it learns the actual table sizes.

AQE respects query hints the same way that static optimization does, and still applies the dynamic optimizations that the hints don't affect.

### Should I use the skew join hint or AQE skew join handling?

Use AQE skew join handling. It's automatic and usually performs better than the skew join hint.

### Why didn't AQE reorder my joins?

AQE doesn't reorder joins at runtime. To improve the join order, collect table statistics so that the cost-based optimizer can choose a better plan. See [Cost-based optimizer](<../cbo.md>).

### Why didn't AQE detect my data skew?

AQE treats a partition as skewed only when both of these conditions are true:

- The partition is larger than `spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes` (default `256MB`).
- The partition is larger than `spark.sql.adaptive.skewJoin.skewedPartitionFactor` (default `5`) times the median partition size.

AQE also handles skew only in shuffle-based joins, which are sort merge joins and shuffle hash joins. It never optimizes skew in broadcast joins. For shuffle-based joins, the join type determines which side AQE can optimize:

| Join type | Skew optimized on left side | Skew optimized on right side |
| --- | --- | --- |
| `INNER` | Yes | Yes |
| `CROSS` | Yes | Yes |
| `LEFT OUTER` | Yes | No |
| `RIGHT OUTER` | No | Yes |
| `LEFT SEMI` | Yes | No |
| `LEFT ANTI` | Yes | No |
| `FULL OUTER` | No | No |

## Legacy

Spark 1.6 introduced a feature called adaptive execution, but AQE in Spark 3.0 is a different feature. Spark 1.6 adaptive execution only coalesces partitions dynamically. AQE is a framework that plans and replans queries based on runtime statistics, and it supports all of the optimizations on this page.
