---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/VACUUM_and_Retention/Recovering_After_VACUUM"
level: 4
type: "concept"
topic: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/VACUUM_and_Retention"
tools: ["Delta_Lake", "Databricks"]
---

# Recovering a Delta Table After VACUUM (FileNotFoundException on Time Travel)

**L4 Advanced** · [↑ VACUUM and Retention](<_index.md>) · See also: [Time Travel and Restore](<../../02_Table_Operations/Time_Travel_and_Restore/_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Time travel works only while the old Parquet files still exist. `VACUUM` deletes them for good, so after it runs, the log still *shows* the old versions but `VERSION AS OF` and `RESTORE` fail with `FileNotFoundException` — and the only way back is outside Delta (storage soft delete or versioning, a backup or clone, or a rebuild from upstream).

### 1. The scenario

A production Delta table gets a wrong update (a bad `UPDATE`, `MERGE` or pipeline run). You plan to fix it with time travel:

```sql
SELECT * FROM prod.sales.orders VERSION AS OF 41;     -- the last good version
-- or: RESTORE TABLE prod.sales.orders TO VERSION AS OF 41;
```

The query fails:

```
java.io.FileNotFoundException: ... part-00003-....snappy.parquet
```

`DESCRIBE HISTORY` still lists version 41. The file is gone. Somebody (or a scheduled job) ran `VACUUM` to save storage cost, and it deleted the files that only the old versions used.

### 2. Why this happens

Every change writes **new** Parquet files. The old files are marked "removed" in `_delta_log` but are **not** deleted. They stay in storage so that time travel, `RESTORE` and running queries keep working.

`VACUUM` is the step that really deletes them. For each file under the table path it asks two questions:

1. Is the file referenced by the **current** version? If yes, keep it.
2. Is the file older than the **retention threshold**? If no, keep it.

Only a file that is *unreferenced and older than the threshold* is deleted. After that:

| Thing | State after VACUUM |
|---|---|
| Current version files | kept |
| `_delta_log` commit JSON (history) | kept (30 days by default) |
| Old-version data files past retention | **deleted from storage** |
| `VERSION AS OF`, `RESTORE`, `TIMESTAMP AS OF` to those versions | **fail** |

So the history is only *metadata*. Without the data files it is a list of things you can no longer read.

### 3. Who runs VACUUM, and when

- **Unity Catalog managed table with Predictive Optimization on:** Databricks runs `VACUUM` for you, and it respects the retention setting.
- **External table, or Predictive Optimization off:** nobody runs it unless a team member or a scheduled job does. A common cause of the incident above is a job added to "reduce the storage bill".
- **Default threshold:** 7 days (`delta.deletedFileRetentionDuration`). The 7-day rule belongs to the **Delta table**, not to Unity Catalog itself.

Rule of thumb: time travel reaches back only as far as *both* clocks allow — data files (7 days) **and** log entries (30 days). See [VACUUM and Retention](<_index.md>).

### 4. The extreme case: retention set to zero

```sql
SET spark.databricks.delta.retentionDurationCheck.enabled = false;  -- turns off the safety guard
VACUUM prod.sales.orders RETAIN 0 HOURS;
```

The guard exists to block exactly this. With zero retention, every file that is not in the **current** version is deleted at once. If the *current* version is the bad one (the usual case after a wrong update), the clean files were in an older version, and they are gone.

Side risk: readers, writers and streams that planned against an older version can fail mid-run, and files from an in-flight write that is not yet committed can be deleted.

### 5. Can the files be recovered? Delta alone: no

`RESTORE`, time travel, the transaction log and Change Data Feed cannot bring the files back. CDF's `_change_data` files are also removed by `VACUUM`. `UNDROP TABLE` only covers dropped *managed* tables, not vacuumed files.

Recovery must come from outside Delta. Options, from best to worst:

**A. Cloud storage soft delete or versioning (the realistic option)**

| Storage | What to look for |
|---|---|
| ADLS Gen2 / Azure Blob | Blob soft delete and container soft delete: undelete inside the retention window |
| AWS S3 | Bucket versioning: a delete only adds a *delete marker* — remove the marker or restore the older object version |
| Google Cloud Storage | Soft delete or object versioning |

Steps:
1. Stop all writers and further `VACUUM` runs on the table.
2. Restore the deleted files to the **exact same paths**.
3. Check the log: `DESCRIBE HISTORY` should still list the target version (log retention is 30 days by default).
4. Run `RESTORE TABLE prod.sales.orders TO VERSION AS OF 41;`
5. Verify row counts and a few key values before reopening the table.

**B. A backup or clone made earlier**
`DEEP CLONE` copy, a storage snapshot, or a cross-region replica. Read the good data from the copy and write the correction back.

**C. Rebuild from upstream**
Rerun the pipeline from the raw or bronze layer, or re-ingest from the source (database, or Kafka if retention still covers the period). This rebuilds the *data*, not the old table version.

**D. Cloud provider support**
Usually a dead end. On S3 without versioning, a delete is permanent.

### 6. Prevention checklist

- Keep production retention at **7 days or more**. Never use `RETAIN 0 HOURS`.
- Run `VACUUM ... DRY RUN` first. It lists the files that would be deleted.
- Turn on **soft delete or versioning** on the storage account or bucket.
- Take a `DEEP CLONE` (or `SHALLOW CLONE` for short windows) before a risky update.
- Set `delta.deletedFileRetentionDuration` as a table property to match your recovery window, and set `delta.logRetentionDuration` to match.
- Enable **Predictive Optimization** where possible, so maintenance follows the table's retention.
- Limit who may run `VACUUM`, and keep the retention check on.

### 7. Common mistakes

- Treating `DESCRIBE HISTORY` as proof that a version can be read → the log is only metadata → test with a small `VERSION AS OF` query.
- Cutting retention to save storage without telling the people who rely on time travel for recovery → agree the window first.
- Assuming Unity Catalog protects old files → it controls access, not file retention.
- Relying on `RESTORE` as the only backup → it works only while the files exist.
- Restoring files to a *different* path → the log points to exact paths; they must match.

### 8. 🎯 Interview kit

**30-second answer:** Time travel needs the old data files. `VACUUM` permanently deletes unreferenced files older than the retention threshold (7 days by default), so afterwards the log still lists the version but reading it throws `FileNotFoundException`. You cannot recover from inside Delta; you restore the files from cloud soft delete or versioning, from a clone or backup, or rebuild from upstream.

**Likely follow-ups:**
- *What if retention is zero?* → everything outside the current version is deleted immediately; only storage-level recovery helps.
- *Does `RESTORE` help after VACUUM?* → No, it needs the files.
- *Does the log survive?* → Yes, for 30 days by default, which is why restored files can be reused with `RESTORE`.
- *How do you prevent it?* → retention ≥ 7 days, `DRY RUN`, soft delete or versioning, clone before risky changes, Predictive Optimization.

### 9. Check yourself
- [ ] Explain why `DESCRIBE HISTORY` still shows a version whose files are gone.
- [ ] List what `VACUUM` keeps and what it deletes.
- [ ] Describe the five steps to recover from S3 versioning or ADLS soft delete.
- [ ] Say why Change Data Feed does not help after a vacuum.
- [ ] Name three controls that prevent this incident.

*Written from own knowledge; storage soft delete limits and Predictive Optimization behaviour change by cloud and plan — verify against current docs before relying on them in production.*
<!-- explainer:end -->
