---
id: "TOOLS/Delta_Lake/04_Streaming_with_Delta/Change_Data_Feed"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Change Data Feed

**L4 Advanced** · [↑ Streaming with Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Change Data Feed (CDF) makes a Delta table record row-level changes (insert, update before/after, delete) per commit, so downstream jobs can process only what changed instead of re-scanning the table.

### 1. The big picture
Normally a Delta table tells you *what it contains now*, not *what changed*. Downstream consumers (silver/gold tables, search indexes, external systems) would otherwise diff snapshots or re-read everything. CDF turns a table into a change source, giving incremental propagation, audit trails and cheap CDC-style pipelines without a separate message bus.

### 2. Core concepts and vocabulary
- **CDF** — feature enabled with `delta.enableChangeDataFeed = true`.
- **`_change_type`** — column with values `insert`, `update_preimage`, `update_postimage`, `delete`.
- **`_commit_version`** — the table version in which the change happened.
- **`_commit_timestamp`** — the commit's timestamp.
- **Pre-image / post-image** — the row before and after an update.
- **`_change_data` folder** — directory in the table where change files are stored for operations that rewrite rows.
- **Starting version/timestamp** — the point from which changes are read.

### 3. How it works, step by step
1. Enable CDF on the table (at creation, or via `ALTER TABLE … SET TBLPROPERTIES`). Only commits *after* that are tracked.
2. Writers use normal `INSERT`, `UPDATE`, `DELETE`, `MERGE`; no code changes.
3. For each commit, Delta records changes: inserts and deletes can be derived from the log's added/removed files, while updates (and merges) write explicit change files under `_change_data`.
4. A reader requests the feed with a start (and optional end) version or timestamp.
5. Rows come back with the three metadata columns; consumers filter by `_change_type` and apply the changes downstream (often with `MERGE`).
6. In streaming, `readChangeFeed` yields micro-batches of changes and the checkpoint remembers progress.

### 4. Worked example
```sql
ALTER TABLE silver.customers SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

UPDATE silver.customers SET tier = 'gold' WHERE id = 7;
DELETE FROM silver.customers WHERE id = 9;

SELECT * FROM table_changes('silver.customers', 3, 5)
ORDER BY _commit_version;
```
```python
changes = (spark.readStream.format("delta")
           .option("readChangeFeed", "true")
           .option("startingVersion", 3)
           .table("silver.customers"))
```
Output reading: for customer 7 you see two rows, `update_preimage` (tier = old) and `update_postimage` (tier = 'gold'), both with the same `_commit_version`; customer 9 appears once as `delete`. A downstream job typically keeps only `insert`, `update_postimage` and `delete` and applies them to a gold table with `MERGE`.

### 5. Under the hood
Change files are Parquet files with the table columns plus `_change_type`; they sit in `_change_data/` and are referenced by `cdc` actions in the log. They obey the same retention as data files: `VACUUM` removes them, so a consumer that falls behind retention loses the ability to read old changes. When an operation only adds whole files (an append) or removes whole files (a partition-wide delete), Delta infers the changes from `add`/`remove` actions and writes no separate change files, keeping overhead low.

Schema changes: the feed uses the schema of the version read; non-additive changes (rename/drop with column mapping) can complicate batch reads across versions.

### 6. Performance and design implications
- Small storage overhead for update/merge-heavy tables; negligible for append-only.
- Consumers read only changed rows, turning full re-scans into incremental work — the main benefit.
- Long retention for change files is needed if consumers run infrequently or must replay.
- Order within a version is not meaningful; use `_commit_version` for ordering and dedupe multiple changes per key.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `delta.enableChangeDataFeed` | turns CDF on | create or alter table |
| `table_changes(name, start[, end])` | SQL change read | batch/incremental |
| `readChangeFeed`, `startingVersion`, `startingTimestamp` | DataFrame/stream options | streaming propagation |
| `spark.databricks.delta.properties.defaults.enableChangeDataFeed` | default for new tables | platform standard |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Downstream tables must stay in sync incrementally | Consumers always need full snapshots anyway |
| You need an audit trail of row changes | The table is huge and heavily rewritten with no consumer for changes |
| You want CDC without running Kafka/Debezium downstream of Delta | You need changes from *before* CDF was enabled (not available) |

### 9. Common mistakes
- Expecting history from before enablement → empty → enable at table creation.
- Letting `VACUUM` outrun slow consumers → change files gone → align retention with consumer lag.
- Treating all rows as upserts → deletes ignored → switch on `_change_type`.
- Using both pre- and post-image in an upsert → duplicates/wrong state → keep only post-image.
- Multiple changes to one key in a window → apply the latest by `_commit_version`.

### 10. 🎯 Interview kit
**30-second answer:** CDF records per-commit row changes with `_change_type`, `_commit_version` and `_commit_timestamp`. Enable it with a table property; read with `table_changes` or the `readChangeFeed` option, and apply it downstream incrementally.

**Structure a longer answer:** clarify (need incremental sync?) → mechanism (`cdc` actions, `_change_data`) → trade-offs (storage, retention) → scenario (bronze → silver → gold propagation).

**Likely follow-ups:**
- *How is an update represented?* → pre- and post-image rows.
- *Can you read changes before enablement?* → No.
- *CDF vs streaming from the table?* → streaming reads appended rows only; CDF includes updates and deletes.

**Signals interviewers look for:** correct handling of change types and retention interplay.

### 11. Check yourself
- [ ] Enable CDF and read changes for a version range.
- [ ] Explain the four `_change_type` values.
- [ ] Write the `MERGE` that applies a change feed to a target.
- [ ] State what happens if VACUUM removes change files a consumer still needs.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Using Change Data Feed
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › Reading a Stream from the Change Data Feed
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Change Data Feed
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Change Data Feed
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Changing Data Feed
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Enabling the change data feed
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Reading the changes feed
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Successful Design Patterns › Change Data Capture
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Change Data Capture
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — B › C

