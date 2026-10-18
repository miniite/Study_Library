---
id: "TOOLS/Delta_Lake/02_Table_Operations"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Working with Delta Tables

**L3 Practitioner** · [↑ Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta tables are created, read, written, updated, deleted and merged with ordinary SQL or the DataFrame/DeltaTable APIs, but every change is an atomic commit that rewrites whole files under the hood.

### 1. The big picture
Once you know that a Delta table is Parquet files plus a log, the day-to-day operations follow a simple pattern: *read* means "resolve the latest snapshot from the log, then scan the live files"; *write* means "produce new files, then commit add/remove actions". What feels like a row-level `UPDATE` in SQL is, physically, a file-level rewrite. Understanding this explains almost every performance behaviour of Delta DML.

This area walks through the lifecycle of a table: creating it and inspecting it, getting data in (append, overwrite, COPY INTO), changing it (UPDATE, DELETE, MERGE), going back in time (history and restore), controlling the schema (enforcement and evolution), and declaring rules (generated columns, constraints). Maintenance and tuning are the next area.

### 2. Core concepts and vocabulary
- **Managed vs path-based table** — a table registered in a metastore/catalog versus one addressed directly by its storage path (`delta.\`/path\``).
- **DataFrameWriter** — `df.write.format("delta")…` entry point for batch writes with modes `append`, `overwrite`, `errorifexists`, `ignore`.
- **DeltaTable API** — Python/Scala object exposing `update`, `delete`, `merge`, `history`, `restore`, `optimize`, `vacuum`.
- **MERGE INTO** — a single statement that upserts source rows into a target by a match condition.
- **Schema enforcement** — writes whose schema does not match are rejected.
- **Schema evolution** — explicit, opt-in changes to the table schema (`mergeSchema`).
- **Generated column** — a column whose value is computed from other columns on write.
- **Constraint** — `NOT NULL` or `CHECK` rule validated on every write.

### 3. How it works, step by step
1. **Create**: `CREATE TABLE … USING DELTA`, or write a DataFrame with `format("delta")`. The first commit writes `metaData` and `protocol` actions.
2. **Append**: new Parquet files, one commit of `add` actions.
3. **Overwrite**: new files `add`ed, previous files `remove`d in the *same* commit — readers see old or new, never a mix. `replaceWhere` limits it to rows matching a predicate.
4. **UPDATE/DELETE**: Delta finds files that may contain matching rows (using statistics), rewrites those files, and commits remove+add.
5. **MERGE**: a join between source and target decides, per row, insert/update/delete; touched files are rewritten.
6. **History/restore**: every commit is queryable; `RESTORE` writes a new commit making an old version current again.

### 4. Worked example
```sql
CREATE TABLE customers (id BIGINT, name STRING, email STRING, tier STRING) USING DELTA;

INSERT INTO customers VALUES (1,'Ada','ada@x.com','gold'),(2,'Bo','bo@x.com','silver');

MERGE INTO customers t
USING updates s ON t.id = s.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

DESCRIBE HISTORY customers;       -- one row per commit: operation, metrics, user
RESTORE TABLE customers TO VERSION AS OF 1;
```
`DESCRIBE HISTORY` shows `operationMetrics` such as `numTargetFilesAdded`, `numTargetRowsUpdated`, which is the first place to look when a MERGE is slow: if it rewrote hundreds of files to change a handful of rows, the match condition is not prunable.

### 5. Under the hood
All DML works on whole Parquet files. A DELETE of one row in a 1 GB file writes a new ~1 GB file minus that row (unless deletion vectors are enabled). MERGE is executed as two passes: first find touched files with an inner join, then rewrite them with a full outer join. Operations are recorded with `commitInfo` carrying the operation name and metrics.

### 6. Performance and design implications
- Put partition or clustering columns in MERGE/UPDATE conditions so file pruning limits rewrites.
- Batch many small changes into one commit instead of many tiny ones.
- Prefer append plus periodic MERGE over row-by-row updates.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `MERGE INTO` | Upsert/delete in one atomic commit | CDC apply, SCD |
| `replaceWhere` | Atomic partial overwrite | Reload one day/partition |
| `RESTORE TABLE` | Roll back to a version | Bad write recovery |
| `mergeSchema` | Allow additive schema change | Controlled evolution |
| `ALTER TABLE … ADD CONSTRAINT` | Add a CHECK rule | Data quality at the door |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| MERGE for upserts with a selective key | Source and target have no prunable predicate on a huge table |
| `overwrite` for full refresh | Concurrent readers need continuous availability of old data (it is atomic, so fine) but cost is a full rewrite |

### 9. Common mistakes
- `mode("overwrite")` on a path intended as append → entire table replaced → check mode; old data is recoverable only through time travel until VACUUM.
- MERGE with duplicate source keys → "multiple source rows matched" error or wrong data → deduplicate the source first.
- Enabling `autoMerge` schema evolution globally → accidental column creep → evolve explicitly.

### 10. 🎯 Interview kit
**30-second answer:** Delta supports full CRUD and MERGE with ACID guarantees; since Parquet is immutable, changes are done by rewriting affected files and committing remove/add actions to the log.

**Structure a longer answer:** clarify → core mechanism → trade-offs → close with a real scenario.

**Likely follow-ups:**
- *Why is a one-row UPDATE expensive?* → File rewrite; mitigate with pruning or deletion vectors.
- *Is overwrite atomic?* → Yes, remove+add in one commit.
- *How do you undo a bad write?* → `RESTORE` or read `VERSION AS OF`.

**Signals interviewers look for:** you reason in files and commits, not rows.

### 11. Check yourself
- [ ] Write a MERGE that upserts and deletes in one statement.
- [ ] Read `operationMetrics` and decide if a MERGE is rewriting too much.
- [ ] Explain the difference between schema enforcement and evolution.
<!-- explainer:end -->

## In this section (study in order)

1. [Creating and Reading Delta Tables](<Creating_and_Reading_Tables/_index.md>) (L4 Advanced)
2. [Writing: Append, Overwrite and COPY INTO](<Writing_Data/_index.md>) (L4 Advanced)
3. [UPDATE, DELETE and MERGE](<Update_Delete_and_Merge/_index.md>) (L4 Advanced)
4. [Time Travel, History and Restore](<Time_Travel_and_Restore/_index.md>) (L4 Advanced)
5. [Schema Enforcement and Evolution](<Schema_Enforcement_and_Evolution/_index.md>) (L4 Advanced)
6. [Generated Columns, Constraints and Identity](<Generated_Columns_and_Constraints/_index.md>) (L4 Advanced)

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Conclusion
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Creating Delta Tables with the DataFrameWriter API
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Writing to a Delta Table
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Table Deletes, Updates, and Merges › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Python
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Using the OverWrite Mode When Writing to a Delta Table
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Writing to Tables
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Building Native Applications with Delta Lake › Merging/updating
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Creating a Delta Table with SQL DDL
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › Python

