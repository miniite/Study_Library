---
id: "TOOLS/Databricks/MS_Learn/21_Tables/row_level_concurrency/03_Avoid_conflicts_using_partitioning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row-level concurrency - Avoid conflicts using partitioning

[← Limitations for row-level concurrency](<02_Limitations_for_row_level_concurre.md>) · [Conflict exceptions →](<04_Conflict_exceptions.md>) · section 3/4 of [Row-level concurrency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Row-level concurrency reduces write conflicts on Delta Lake tables by detecting changes at the row level, so concurrent writes to different rows don't conflict.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For all cases marked "can conflict" in the conflict matrices, a conflict occurs only if the two operations affect the same set of files. To make two sets of files disjoint, partition the table by the same columns used in operation conditions.

**Example:**

The commands `UPDATE table WHERE date > '2010-01-01' ...` and `DELETE table WHERE date < '2010-01-01'` conflict if the table is not partitioned by date, because both can attempt to modify the same files. Partitioning the table by `date` avoids the conflict.

Note

Partitioning a table by a column with high cardinality can lead to performance issues due to the large number of subdirectories.

### Avoid conflicts with explicit partition filters

This exception is often raised during concurrent `DELETE`, `UPDATE`, or `MERGE` operations that might read the same partition even when updating different partitions. Make the separation explicit in the operation condition:

```scala
// Problem: Condition can scan the entire table
deltaTable.as("t").merge(
    source.as("s"),
    "s.user_id = t.user_id AND s.date = t.date AND s.country = t.country")
  .whenMatched().updateAll()
  .whenNotMatched().insertAll()
  .execute()

// Solution: Add explicit partition filters
deltaTable.as("t").merge(
    source.as("s"),
    "s.user_id = t.user_id AND s.date = t.date AND s.country = t.country AND t.date = '" + date + "' AND t.country = '" + country + "'")
  .whenMatched().updateAll()
  .whenNotMatched().insertAll()
  .execute()
```
