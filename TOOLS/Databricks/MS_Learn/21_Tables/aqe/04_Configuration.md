---
id: "TOOLS/Databricks/MS_Learn/21_Tables/aqe/04_Configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Adaptive query execution - Configuration

[← Identify applied optimizations in a query plan](<03_Identify_applied_optimizations_in.md>) · [Frequently asked questions (FAQ) →](<05_Frequently_asked_questions_FAQ.md>) · section 4/5 of [Adaptive query execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Adaptive query execution (AQE) re-optimizes Spark queries at runtime in Azure Databricks, coalescing partitions, switching join strategies, and handling skew.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These Apache Spark configuration properties control AQE. Most workloads don't need to change the defaults.

### Enable AQE and tune individual optimizations

Use these properties to turn AQE on or off and to tune auto-optimized shuffle, broadcast join switching, and empty relation propagation:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `spark.databricks.optimizer.adaptive.enabled` | `Boolean` | `true` | Turns adaptive query execution on or off. |
| `spark.sql.shuffle.partitions` | `Integer` | `200` | The default number of partitions to use when shuffling data for joins or aggregations. Set it to `auto` to enable auto-optimized shuffle, which sets this number based on the query plan and the query input data size. For Structured Streaming, you can't change this value between query restarts from the same checkpoint location. |
| `spark.databricks.adaptive.autoBroadcastJoinThreshold` | `Byte String` | `30MB` | The size threshold for switching a sort merge join to a broadcast hash join at runtime. |
| `spark.databricks.adaptive.emptyRelationPropagation.enabled` | `Boolean` | `true` | Turns dynamic empty relation propagation on or off. |

### Dynamically coalesce partitions

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `spark.sql.adaptive.coalescePartitions.enabled` | `Boolean` | `true` | Turns partition coalescing on or off. |
| `spark.sql.adaptive.advisoryPartitionSizeInBytes` | `Byte String` | `64MB` | The target size after coalescing. Coalesced partitions are close to, but no larger than, this size. |
| `spark.sql.adaptive.coalescePartitions.minPartitionSize` | `Byte String` | `1MB` | The minimum size of partitions after coalescing. Coalesced partitions are no smaller than this size. |
| `spark.sql.adaptive.coalescePartitions.minPartitionNum` | `Integer` | Two times the number of cluster cores | The minimum number of partitions after coalescing. Don't set this property, because setting it overrides `spark.sql.adaptive.coalescePartitions.minPartitionSize`. |

### Dynamically handle skew join

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `spark.sql.adaptive.skewJoin.enabled` | `Boolean` | `true` | Turns skew join handling on or off. |
| `spark.sql.adaptive.skewJoin.skewedPartitionFactor` | `Integer` | `5` | The multiplier for the median partition size that a partition must exceed to be considered skewed. |
| `spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes` | `Byte String` | `256MB` | The minimum size that a partition must exceed to be considered skewed. |

AQE treats a partition as skewed only when both of these conditions are true: `(partition size > skewedPartitionFactor * median partition size)` and `(partition size > skewedPartitionThresholdInBytes)`.
