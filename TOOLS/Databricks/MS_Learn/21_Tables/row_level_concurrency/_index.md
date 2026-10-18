---
id: "TOOLS/Databricks/MS_Learn/21_Tables/row_level_concurrency"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row-level concurrency

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency)

<!-- explainer:start -->
> **From Microsoft Learn** - Row-level concurrency reduces write conflicts on Delta Lake tables by detecting changes at the row level, so concurrent writes to different rows don't conflict.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row-level concurrency reduces conflicts between concurrent write operations by detecting changes at the row level and automatically resolving conflicts that occur when concurrent writes update or delete different rows in the same data file.

Without row-level concurrency, two concurrent operations can conflict when they modify the same data files, even if they change different rows. This causes failures in workloads such as concurrent `MERGE`, `UPDATE`, or `DELETE` jobs against the same table. See [Write conflicts without row-level concurrency](#write-conflicts).

## Sections (read in order)

1. [Requirements for row-level concurrency + Conflict matrix with row-level concurrency](<01_Requirements_for_row_level_concurr.md>)
2. [Limitations for row-level concurrency](<02_Limitations_for_row_level_concurre.md>)
3. [Avoid conflicts using partitioning](<03_Avoid_conflicts_using_partitioning.md>)
4. [Conflict exceptions](<04_Conflict_exceptions.md>)
