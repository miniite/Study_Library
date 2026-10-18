---
id: "TOOLS/Delta_Lake/02_Table_Operations/Writing_Data"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Writing: Append, Overwrite and COPY INTO

**L4 Advanced** · [↑ Working with Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta writes are atomic: append adds files, overwrite swaps them (optionally only matching partitions), and COPY INTO loads files idempotently.

### 1. The big picture
Every write produces Parquet files first and becomes visible only when a commit entry is added to the log. A job that fails midway leaves orphan files but no partial table. This is the reason a rerun is safe and why readers never see half a batch.

### 2. Core concepts and vocabulary
- **Append** — add new files; existing data stays.
- **Overwrite** — logically remove existing files and add new ones in one commit.
- **Dynamic partition overwrite / `replaceWhere`** — replace only the targeted partitions/rows.
- **`COPY INTO`** — SQL command that loads new files from a path and skips ones already loaded.
- **Save mode** — `append`, `overwrite`, `errorifexists`, `ignore`.
- **Idempotent write** — producer-supplied `txnAppId`/`txnVersion` prevents duplicate commits on retry.

### 3. How it works, step by step
1. Executors write Parquet files to the table directory.
2. The driver collects the list of added files and statistics.
3. It attempts to write the next numbered JSON commit (atomic put-if-absent).
4. On conflict with another writer, it checks logical conflicts and retries or fails.
5. Readers see the new version only after the commit file exists.

### 4. Worked example
```python
# append
df.write.format("delta").mode("append").saveAsTable("events")

# replace one day only
(df.write.format("delta").mode("overwrite")
   .option("replaceWhere", "event_date = '2026-10-13'")
   .saveAsTable("events"))
```
```sql
COPY INTO events
FROM 's3://landing/events/'
FILEFORMAT = JSON
FORMAT_OPTIONS ('inferSchema' = 'true')
COPY_OPTIONS ('mergeSchema' = 'true');
```
Re-running the `COPY INTO` loads zero rows because the files were already tracked.

### 5. Under the hood
`replaceWhere` validates that all new rows satisfy the predicate, otherwise it fails — protecting against accidental overwrites. Overwrite does not delete files from storage; it marks them removed, so time travel still works until `VACUUM`. `COPY INTO` keeps per-table state of loaded file paths. `spark.databricks.delta.optimizeWrite.enabled` and auto compaction reduce small files from frequent appends.

### 6. Performance and design implications
- Many small appends create many small files; batch them or enable optimized write.
- Overwriting a full table is a metadata swap but rewrites all data; prefer partition-scoped replace.
- Control parallel writers: concurrent appends to the same table are fine; concurrent overwrites of overlapping data conflict.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `mode("append")` | Add data | Event streams, batches |
| `replaceWhere` | Atomic scoped replace | Reprocessing a day |
| `partitionOverwriteMode=dynamic` | Replace touched partitions | Partitioned reload |
| `COPY INTO` | Idempotent file load | Landing-zone ingestion |
| `txnAppId` / `txnVersion` | Idempotent writes | Retries in foreachBatch |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Append for immutable facts | Duplicates are possible on retries (use MERGE/txn ids) |
| replaceWhere for corrections | Data spans many partitions with mixed predicates |
| COPY INTO for batch file loads | Continuous streaming ingestion (use Auto Loader) |

### 9. Common mistakes
- `mode("overwrite")` with no predicate on a shared table → everything replaced → use replaceWhere.
- Retried append duplicates rows → duplicates → use MERGE or idempotent txn options.
- Thousands of tiny appends → slow reads → compact.

### 10. 🎯 Interview kit
**30-second answer:** Writers produce Parquet files then atomically commit them to the log; append adds files, overwrite removes and adds in one commit, and COPY INTO tracks loaded files for idempotence.
**Likely follow-ups:** *Failed job?* → orphan files, no visible change. *Overwrite and history?* → old version still readable.
**Signals interviewers look for:** atomicity through the log, scoped overwrite, small-file awareness.

### 11. Check yourself
- [ ] Reprocess one partition safely.
- [ ] Explain why a failed write leaves the table intact.
- [ ] Describe how COPY INTO avoids duplicates.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › Overwrite mode
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › INSERT OVERWRITE
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Python
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Append mode
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Using the DataFrameWriter to Set Custom Metadata
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Conclusion › T
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Inserting Data with the SQL COPY INTO Command
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Write multiple writes to the same file
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Writing a Parquet file
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Markdown magic command

