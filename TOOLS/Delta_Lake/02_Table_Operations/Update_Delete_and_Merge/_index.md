---
id: "TOOLS/Delta_Lake/02_Table_Operations/Update_Delete_and_Merge"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# UPDATE, DELETE and MERGE

**L4 Advanced** · [↑ Working with Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** UPDATE, DELETE and MERGE on Delta are copy-on-write transactions: matching files are rewritten (or masked with deletion vectors) and committed atomically in the log.

### 1. The big picture
Plain Parquet cannot change a row. Delta can, because a DML statement finds the affected files, writes replacements and commits `remove` + `add` actions in one atomic step. MERGE (upsert) is the workhorse of CDC and slowly changing dimensions: match source to target and apply insert/update/delete rules in one pass.

### 2. Core concepts and vocabulary
- **Copy-on-write** — rewrite whole affected files; old ones are logically removed.
- **Deletion vector (DV)** — bitmap marking rows deleted/updated without rewriting the file.
- **MERGE clauses** — `WHEN MATCHED`, `WHEN NOT MATCHED [BY TARGET]`, `WHEN NOT MATCHED BY SOURCE`.
- **Predicate** — condition used to locate target files; narrower means fewer files touched.
- **Write conflict** — concurrent transactions touching the same files; one fails and retries.

### 3. How it works, step by step
1. **Find** — scan target (using partition filters and stats) to identify files containing matches.
2. **Rewrite** — read those files, apply changes, write new Parquet files.
3. **Commit** — atomically `remove` old files and `add` new ones in one JSON commit.
4. Nothing is visible to readers until the commit lands; failures leave only orphan files.

### 4. Worked example
```sql
MERGE INTO dim_customer t
USING staging_customer s
  ON t.customer_id = s.customer_id
WHEN MATCHED AND s.deleted = true THEN DELETE
WHEN MATCHED THEN UPDATE SET t.email = s.email, t.updated_at = s.updated_at
WHEN NOT MATCHED THEN INSERT (customer_id, email, updated_at)
     VALUES (s.customer_id, s.email, s.updated_at);

UPDATE orders SET status = 'shipped' WHERE order_id = 42;
DELETE FROM orders WHERE order_date < '2020-01-01';
```
```python
from delta.tables import DeltaTable
(DeltaTable.forName(spark, "dim_customer").alias("t")
   .merge(updates.alias("s"), "t.customer_id = s.customer_id")
   .whenMatchedUpdateAll().whenNotMatchedInsertAll().execute())
```
`DESCRIBE HISTORY` shows `numTargetRowsUpdated`, `numTargetFilesAdded/Removed`, etc.

### 5. Under the hood
MERGE runs two passes: an inner join to find touched files, then an outer join to rewrite them. A source with duplicate keys matching one target row raises an error, because the result would be ambiguous; deduplicate first. With deletion vectors enabled, DELETE/UPDATE/MERGE can write a small DV instead of rewriting a file, deferring the rewrite to `OPTIMIZE`/`REORG`.

### 6. Performance and design implications
- Put partition/cluster columns in the ON condition to prune files.
- Many tiny updates over a large unpartitioned table rewrite many files — batch changes.
- Keep source small and deduplicated; broadcast it when possible.
- Concurrent MERGEs on disjoint partitions succeed; overlapping ones conflict.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `MERGE INTO` | Upsert/delete in one transaction | CDC, SCD |
| `WHEN NOT MATCHED BY SOURCE` | Act on target-only rows | Sync/full refresh |
| `delta.enableDeletionVectors` | Merge-on-read style DML | Frequent small changes |
| `spark.databricks.delta.merge.repartitionBeforeWrite` | Control output files | Merge file sizes |
| `DESCRIBE HISTORY` | See metrics | Tuning |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| MERGE for idempotent upserts | Pure append data (use INSERT) |
| Deletion vectors for sparse updates | Mostly full-file rewrites anyway |
| Partition-aligned ON conditions | Predicate spans the whole table |

### 9. Common mistakes
- Duplicate source keys → "multiple source rows matched" failure → dedupe by latest.
- Non-selective ON clause → rewrite of whole table → add partition/cluster predicates.
- Running overlapping MERGEs → `ConcurrentModificationException` → serialize or isolate by partition.

### 10. 🎯 Interview kit
**30-second answer:** DML on Delta finds affected files, writes new versions and commits remove/add actions atomically; MERGE does insert/update/delete in one statement driven by a join.
**Likely follow-ups:** *Why rewrite files?* → Parquet is immutable. *How do DVs help?* → avoid rewriting on small changes.
**Signals interviewers look for:** file-level granularity and the cost of non-selective predicates.

### 11. Check yourself
- [ ] Write an upsert with delete handling.
- [ ] Explain why duplicate source keys fail.
- [ ] Read MERGE metrics from history.
<!-- explainer:end -->

## In this section (study in order)

1. [MERGE Patterns and Tuning](<Merge_Patterns_and_Tuning/_index.md>) (L5 Expert)

## References

- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 6Extracting from Source and Loading to Bronze(#contents.xhtml_ch06a) (cont.)
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Merge-on-Read
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Table Deletes, Updates, and Merges › Modifying unmatched rows using MERGE
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Conclusion › U
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › The ignoreChanges setting
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › The ignoreDeletes setting
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — C
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Exploring Databricks SQL › Republishing a New Version
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Lifetime
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Coalesce a DataFrame to 4 partitions › Best practices

