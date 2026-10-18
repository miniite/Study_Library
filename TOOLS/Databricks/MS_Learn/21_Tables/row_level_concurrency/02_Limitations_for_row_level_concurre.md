---
id: "TOOLS/Databricks/MS_Learn/21_Tables/row_level_concurrency/02_Limitations_for_row_level_concurre"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row-level concurrency - Limitations for row-level concurrency

[← Requirements for row-level concurrency + Conflict matrix with row-level concurrency](<01_Requirements_for_row_level_concurr.md>) · [Avoid conflicts using partitioning →](<03_Avoid_conflicts_using_partitioning.md>) · section 2/4 of [Row-level concurrency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Row-level concurrency reduces write conflicts on Delta Lake tables by detecting changes at the row level, so concurrent writes to different rows don't conflict.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Limitations apply for row-level concurrency. For these operations, conflict resolution follows normal concurrency for write conflicts. See [Write conflicts without row-level concurrency](#write-conflicts).

| Limitation | Description |
| --- | --- |
| Complex conditional clauses | Conditions on complex data types (structs, arrays, maps), non-deterministic expressions, subqueries, and correlated subqueries |
| `MERGE` predicate requirement | In Databricks Runtime 14.2, `MERGE` commands must use an explicit predicate on the target table to filter rows matching the source table |
| Performance tradeoff | Row-level conflict detection can increase total execution time. With many concurrent transactions, the writer prioritizes latency over conflict resolution |

All limitations for deletion vectors also apply. See [Limitations](<../deletion_vectors.md#limitations>).
