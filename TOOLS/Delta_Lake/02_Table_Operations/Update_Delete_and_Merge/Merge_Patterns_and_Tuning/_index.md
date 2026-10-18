---
id: "TOOLS/Delta_Lake/02_Table_Operations/Update_Delete_and_Merge/Merge_Patterns_and_Tuning"
level: 5
type: "curriculum"
curriculum: "lakehouse"
---

# MERGE Patterns and Tuning

**L5 Expert** · [↑ UPDATE, DELETE and MERGE](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** `MERGE` upserts a source into a Delta target in one atomic operation, and its cost depends on how many target files must be found and rewritten — so tuning means narrowing the join, deduplicating the source and laying out the target well.

### 1. The big picture
`MERGE INTO` combines insert, update and delete based on a join condition. It is the workhorse for CDC apply, SCD, deduplication and incremental loads. Internally it is two passes over the data (find matching files, then rewrite them), so on large tables an untuned merge rewrites far more than necessary.

### 2. Core concepts and vocabulary
- **Source / target** — the incoming data and the Delta table being modified.
- **Merge condition** — join predicate deciding match vs no match.
- **Clauses** — `WHEN MATCHED [AND cond] THEN UPDATE/DELETE`, `WHEN NOT MATCHED [BY TARGET] THEN INSERT`, `WHEN NOT MATCHED BY SOURCE THEN UPDATE/DELETE`.
- **Touched files** — target files containing at least one matched row; these are rewritten entirely.
- **Duplicate-match error** — raised when multiple source rows match one target row for an update/delete.
- **Insert-only merge** — only `WHEN NOT MATCHED INSERT`; cheaper because nothing is rewritten.
- **Low shuffle merge / deletion vectors** — runtime features that reduce rewrite cost.

### 3. How it works, step by step
1. **Find touched files**: join source and target (using file-level stats to prune) to identify which target files have matches.
2. **Rewrite**: read only those files, apply update/delete/insert logic, write new files.
3. **Commit**: one atomic commit removes old files and adds new ones (plus inserted rows as new files).
4. Cost ≈ shuffle of the source + size of touched files, *not* total table size — if the matches are clustered.

Common patterns:
| Pattern | Clauses |
|---|---|
| Upsert | MATCHED UPDATE, NOT MATCHED INSERT |
| CDC apply | MATCHED AND op='D' DELETE; MATCHED UPDATE; NOT MATCHED AND op<>'D' INSERT |
| Dedup insert | NOT MATCHED INSERT only |
| Full sync | plus NOT MATCHED BY SOURCE DELETE |
| SCD2 | MATCHED close old row; insert new row (union trick) |

### 4. Worked example
```sql
-- 1. Dedupe the source to the latest change per key
CREATE OR REPLACE TEMP VIEW latest AS
SELECT * FROM (
  SELECT *, row_number() OVER (PARTITION BY id ORDER BY seq DESC) rn FROM changes
) WHERE rn = 1;

-- 2. Merge with partition pruning
MERGE INTO sales t
USING latest s
ON t.id = s.id AND t.sale_date = s.sale_date          -- sale_date prunes files
WHEN MATCHED AND s.op = 'D' THEN DELETE
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED AND s.op <> 'D' THEN INSERT *;
```
Check results with `DESCRIBE HISTORY sales`: operationMetrics shows `numTargetRowsUpdated`, `numTargetRowsInserted`, `numTargetFilesAdded/Removed`, `executionTimeMs`, `scanTimeMs`, `rewriteTimeMs`. If `numTargetFilesRemoved` is close to the table's file count for a small change set, the merge condition is not selective.

### 5. Under the hood
Phase 1 is an inner join to find touched files; phase 2 is an outer join of the source with the touched files. A non-selective condition (only `t.id = s.id` on randomly distributed ids) makes almost every file "touched". Data skipping uses min/max stats, so ordering the target by the join key (Z-order/cluster) makes matches concentrate in few files. Adding a known range, e.g. `t.sale_date >= current_date - 7`, lets the planner prune. Duplicate source matches make semantics ambiguous, hence the error. Newer engines use deletion vectors so updated rows are marked deleted rather than rewriting whole files.

### 6. Performance and design implications
- Always add partition/date predicates to the ON clause when you know the range of affected data.
- Dedupe the source first; filter the source to needed columns.
- Z-order/cluster the target on the merge key; compact small files beforehand.
- Prefer smaller files for merge-heavy tables (less rewrite per touched file) vs larger for read-heavy — find a balance.
- Use broadcast hints for small sources.
- Insert-only merges are far cheaper than updates.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `MERGE INTO … ON … WHEN …` | upsert/delete | CDC, SCD, dedupe |
| `NOT MATCHED BY SOURCE` | handle target rows missing from source | full-sync tables |
| `spark.databricks.delta.merge.repartitionBeforeWrite` | repartition output | many small files after merge |
| Deletion vectors (`delta.enableDeletionVectors`) | cheaper updates/deletes | frequent small changes |
| `OPTIMIZE ZORDER BY (key)` | cluster by key | before heavy merges |
| `DESCRIBE HISTORY` metrics | tuning feedback | every tuning iteration |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Incremental changes are small relative to the table | Source is the whole table: overwrite/replace may be cheaper |
| Need atomic upsert + delete | Simple appends: use INSERT |
| Merge key is clustered | Key is random and the table huge: expect big rewrites |

### 9. Common mistakes
- Duplicate source keys → "multiple source rows matched" → dedupe by latest sequence.
- No pruning predicate → whole-table rewrite → add partition/date conditions.
- Merging a huge source with every column → shuffle cost → project needed columns.
- Parallel merges on overlapping data → concurrency conflicts → partition-scoped conditions.
- Ignoring `numTargetFilesRemoved` → hidden rewrite cost → check metrics.

### 10. 🎯 Interview kit
**30-second answer:** MERGE joins source to target, rewrites only the target files containing matches, and commits atomically. Tune it by pruning the join with partition predicates, deduping the source, clustering the target on the key and checking the operation metrics.

**Structure a longer answer:** clarify (change volume, key distribution) → mechanism (two phases) → trade-offs (rewrite cost, concurrency) → scenario (CDC apply to a large silver table).

**Likely follow-ups:**
- *Why the duplicate match error?* → ambiguous update.
- *How to speed up?* → pruning, Z-order, smaller files, deletion vectors.
- *Merge vs overwrite?* → size of change vs table.

**Signals interviewers look for:** reading merge metrics and linking them to file layout.

### 11. Check yourself
- [ ] Write a CDC-apply merge with deletes.
- [ ] Diagnose a slow merge using `DESCRIBE HISTORY` metrics.
- [ ] Explain why dedupe is required before merge.
- [ ] Describe two layout changes that speed up merges.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › Merge
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — D
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Merging Data
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Data-based optimizations in Apache Spark › Use case
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 8: Performance Tuning and Optimization › Strategies for Optimizing Complex Transformations and Joins
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Python › Wide transformations
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Pulling Changes from GitHub
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 5: Data Quality and Validation › Strategies for Managing and Correcting Data Anomalies and Outliers
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Explain the optimized query plan › Explain the optimized query plan \

