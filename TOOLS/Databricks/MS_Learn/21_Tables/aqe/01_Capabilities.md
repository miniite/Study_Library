---
id: "TOOLS/Databricks/MS_Learn/21_Tables/aqe/01_Capabilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Adaptive query execution - Capabilities

[← overview](<_index.md>) · [Query plans →](<02_Query_plans.md>) · section 1/5 of [Adaptive query execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Adaptive query execution (AQE) re-optimizes Spark queries at runtime in Azure Databricks, coalescing partitions, switching join strategies, and handling skew.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AQE has four major features:

- Dynamically changes sort merge join into broadcast hash join.
- Dynamically coalesces partitions (combine small partitions into reasonably sized partitions) after shuffle exchange. Very small tasks have worse I/O throughput and tend to suffer more from scheduling overhead and task setup overhead. Combining small tasks saves resources and improves cluster throughput.
- Dynamically handles skew in sort merge join and shuffle hash join by splitting (and replicating if needed) skewed tasks into roughly evenly sized tasks.
- Dynamically detects and propagates empty relations, which are parts of a query that return no rows.

## Supported queries

AQE applies to queries that meet both of these conditions:

- The query isn't a streaming query.
- The query contains at least one exchange (usually from a join, aggregate, or window), at least one subquery, or both.

AQE re-optimizes every supported query, but the result might be the same plan that the optimizer compiled before the query ran. To check whether AQE changed a query's plan, see [Query plans](#query-plans).
