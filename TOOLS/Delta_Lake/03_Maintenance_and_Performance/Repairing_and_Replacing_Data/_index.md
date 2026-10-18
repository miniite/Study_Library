---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/Repairing_and_Replacing_Data"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Repairing, Restoring and Replacing Table Data

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Because every Delta commit is versioned, you can undo a bad change with `RESTORE`, and replace a table's contents atomically with `INSERT OVERWRITE`/`replaceWhere`/`CREATE OR REPLACE` — without dropping the table or losing its history.

### 1. The big picture
Pipelines fail: a bad join duplicates rows, a buggy job deletes the wrong partition, a source sends corrupted data. In a plain data lake you would rebuild from backups. In Delta, the transaction log keeps earlier table states, so recovery is a metadata operation: point the table back at an earlier set of files, or atomically swap in a corrected result. This lesson covers the three repair patterns (restore, targeted overwrite, full replacement) and how they interact with retention.

### 2. Core concepts and vocabulary
- **RESTORE** — command that makes the table's current state equal to an earlier version or timestamp.
- **Version / timestamp** — identifiers of earlier table states shown in `DESCRIBE HISTORY`.
- **Overwrite** — replaces table data in one atomic commit (old files tombstoned, new files added).
- **`replaceWhere`** — selective overwrite: only rows matching a predicate are replaced; the write fails if the new data violates the predicate.
- **`CREATE OR REPLACE TABLE`** — replaces definition and data while preserving history (unlike `DROP` + `CREATE`).
- **Reconciliation** — comparing source and target (counts, checksums, key differences) to prove a repair or migration is correct.
- **Repair run (workflow)** — re-running only the failed tasks of a job instead of the whole pipeline.

### 3. How it works, step by step
**Restoring:**
1. Find the last good state: `DESCRIBE HISTORY t` and inspect the operations/metrics around the bad commit.
2. Verify it: `SELECT … FROM t VERSION AS OF n` or `TIMESTAMP AS OF`.
3. Run `RESTORE TABLE t TO VERSION AS OF n`.
4. Delta computes the diff between the current files and version *n*'s files, then commits a new version that re-adds missing files and removes extra ones. No data is copied.
5. The restore itself is a new entry in history, so it can be inspected (and even undone).

**Replacing:**
1. Prepare corrected data in a staging view/table.
2. Write it with the narrowest operation that fits: `replaceWhere` for a slice, `INSERT OVERWRITE`/overwrite mode for everything, `CREATE OR REPLACE` if the schema changes too.
3. Run reconciliation queries to confirm counts/aggregates match the expected source.

### 4. Worked example
```sql
-- A job at 10:05 deleted March by mistake
DESCRIBE HISTORY sales.orders;                    -- version 41 = DELETE, 40 = last good

SELECT count(*) FROM sales.orders VERSION AS OF 40;   -- sanity check
RESTORE TABLE sales.orders TO VERSION AS OF 40;       -- undo

-- Alternatively, recompute only March and replace just that slice
INSERT INTO sales.orders REPLACE WHERE order_date >= '2026-03-01' AND order_date < '2026-04-01'
SELECT * FROM staging.orders_march_fixed;
```
```python
(fixed_df.write.format("delta").mode("overwrite")
   .option("replaceWhere", "order_date >= '2026-03-01' AND order_date < '2026-04-01'")
   .saveAsTable("sales.orders"))
```
`DESCRIBE HISTORY` afterwards shows a `RESTORE` operation with `numRestoredFiles` and `numRemovedFiles`. After the slice overwrite, rows outside March are untouched, and if `fixed_df` contained a row outside March the write would fail the predicate check rather than silently adding it.

### 5. Under the hood
`RESTORE` works because the earlier version's `add` file entries are reconstructed from the log; it then writes `add`/`remove` actions to move the table to that file set. It therefore **requires the data files to still exist**. If `VACUUM` has already deleted files for that version, the restore fails with a missing-file error. Likewise the log entries for that version must not have been cleaned up.

Restore does not roll back history: version numbers keep increasing. Concurrent writers are handled by optimistic concurrency, so a restore racing a write may hit a conflict and need a retry. Properties such as table constraints and schema are restored with the version's metadata, which can surprise downstream jobs expecting the newer schema.

### 6. Performance and design implications
- `RESTORE` is fast (metadata only) regardless of table size, but readers see a different file set immediately, so announce it.
- Large overwrites rewrite many files — use `replaceWhere` aligned to partitions to limit the work.
- Keep retention long enough to cover your detection window: if a bug is noticed after 10 days and retention is 7, restore is impossible.
- Pair repairs with reconciliation counts/checksums, and log them (e.g. job audit table).

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE HISTORY` | list versions, operations, metrics | locate the bad commit |
| `RESTORE TABLE … TO VERSION AS OF n` / `TIMESTAMP AS OF` | revert table state | wrong delete/update/merge |
| `INSERT OVERWRITE` / `mode("overwrite")` | replace all data | full reload |
| `replaceWhere` / `REPLACE WHERE` | replace a slice atomically | reprocess a day/partition |
| `CREATE OR REPLACE TABLE` | replace schema + data keeping history | schema redesign |
| Job "repair run" | re-run failed tasks only | partial pipeline failure |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| `RESTORE` — the whole table state is wrong, files still retained | Good changes happened after the bad one and must be kept |
| `replaceWhere` — one slice is wrong and source is available | The predicate is hard to express or data spans slices |
| `CREATE OR REPLACE` — schema must change | Downstream readers cannot tolerate schema change mid-day |
| `DROP` + `CREATE` — almost never | You need time travel: this destroys history |

### 9. Common mistakes
- Dropping and recreating a table to "fix" it → history and time travel lost → use `CREATE OR REPLACE` or `RESTORE`.
- Restoring after `VACUUM` → fails → set retention to cover your detection time.
- Restoring when good commits came after the bad one → they are discarded too → replay or use `replaceWhere` instead.
- Overwriting without `replaceWhere` → entire table replaced → always scope the overwrite.
- Skipping reconciliation → silent mismatch → compare counts and aggregates to the source.

### 10. 🎯 Interview kit
**30-second answer:** `DESCRIBE HISTORY` finds the bad commit, `RESTORE TABLE … TO VERSION AS OF n` reverts it as a metadata-only commit, provided the old files weren't vacuumed. For partial fixes use `replaceWhere`; for schema changes use `CREATE OR REPLACE`, not drop/create.

**Structure a longer answer:** clarify (what broke, how long ago) → mechanism (log diff, new commit) → trade-offs (loses later good commits, needs retention) → scenario (accidental delete discovered the next morning).

**Likely follow-ups:**
- *Is restore destructive?* → No, it is a new version; history remains.
- *What if vacuum ran?* → Restore fails.
- *Restore vs time-travel read?* → read is non-mutating; restore changes the table.

**Signals interviewers look for:** link between retention and recoverability; choosing the narrowest repair.

### 11. Check yourself
- [ ] Recover from an accidental `DELETE` using history and restore.
- [ ] Explain why `RESTORE` can fail after `VACUUM`.
- [ ] Write a `replaceWhere` that fixes one day of data.
- [ ] Say why `CREATE OR REPLACE` is safer than drop + create.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Repairing, Restoring, and Replacing Table Data
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Restoring a Table
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › RESTORE Considerations and Warnings
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Running the Job › Repairing runs
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Accelerating Unity Catalog Adoption › Reconciliation
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Printing first 5 records of the dataset › Cleaning data
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Remove rows with missing values › Remove rows with missing values\
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Narrow and wide transformations in Apache Spark › Wide transformations
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Repartitioning and coalescing in Apache Spark › Repartitioning data
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Decommissioning the Old System

