---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/VACUUM_and_Retention"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# VACUUM and Retention

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta never physically deletes data files on its own — `VACUUM` removes files that are no longer referenced *and* older than the retention window, and that window is exactly how far back time travel can reach.

### 1. The big picture
Every `UPDATE`, `DELETE`, `MERGE` or `OPTIMIZE` on a Delta table writes *new* Parquet files and records in the transaction log that the old ones are "removed". The old files stay in storage, which is what makes time travel, `RESTORE` and concurrent readers possible. The price is that storage grows with every rewrite. `VACUUM` is the clean-up step that finally deletes the stale files.

Two separate retention clocks exist, and mixing them up is the classic confusion: one for **data files** (default 7 days, enforced by `VACUUM`) and one for **log entries** (default 30 days, enforced automatically when a checkpoint is written). Time travel to a version needs both its log entries and the data files that version referenced.

### 2. Core concepts and vocabulary
- **Stale (tombstoned) file** — a data file whose `remove` action is in the log; no current version references it.
- **Retention threshold** — minimum age of a stale file before `VACUUM` may delete it. Default `7 days`.
- **`delta.deletedFileRetentionDuration`** — table property controlling that threshold for data files (e.g. `interval 365 days`).
- **`delta.logRetentionDuration`** — how long commit/log JSON files are kept (default 30 days); cleanup happens at checkpoint time.
- **Retention duration check** — safety guard (`spark.databricks.delta.retentionDurationCheck.enabled`, default true) that refuses `RETAIN` values below the table's threshold.
- **`DRY RUN`** — lists the files that would be deleted without deleting them.
- **Orphan/untracked file** — a file in the table directory that the log never mentioned (e.g. from a failed write); `VACUUM` removes these too once old enough.

### 3. How it works, step by step
1. `VACUUM` reads the current log state and builds the set of files referenced by the latest version.
2. It lists the table directory, ignoring paths that start with `_` or `.` (so `_delta_log` and `_checkpoints` are safe).
3. Any file not in the referenced set whose modification time is older than the retention threshold becomes a delete candidate.
4. Deletes run in parallel on the cluster (big tables can take a while; the listing is the expensive part on cloud storage).
5. The operation records `VACUUM START` / `VACUUM END` entries in the log, visible in `DESCRIBE HISTORY` with `numDeletedFiles` metrics.

What it does **not** do: delete log files, delete files still referenced by the current version, or change table contents. After it runs, versions that needed the deleted files can no longer be read.

| Clock | Property | Default | Who enforces it |
|---|---|---|---|
| Data files | `delta.deletedFileRetentionDuration` | 7 days | `VACUUM` (manual/scheduled) |
| Log entries | `delta.logRetentionDuration` | 30 days | automatic at checkpoint |

### 4. Worked example
```sql
-- 1. Preview first
VACUUM taxidb.tripData DRY RUN;

-- 2. Run with the table's default threshold
VACUUM taxidb.tripData;

-- 3. Keep a full year of history for audit/regulatory needs
ALTER TABLE taxidb.tripData SET TBLPROPERTIES (
  delta.logRetentionDuration         = 'interval 365 days',
  delta.deletedFileRetentionDuration = 'interval 365 days'
);

-- 4. Confirm what VACUUM did
DESCRIBE HISTORY taxidb.tripData;   -- look for VACUUM END, numDeletedFiles
```
Walk-through: the dry run returns a list of `part-*.parquet` paths; the real run deletes them and logs the count. If you then run `SELECT * FROM taxidb.tripData VERSION AS OF 0` and version 0's files were vacuumed, the read fails with a file-not-found error. Setting **both** properties to 365 days is required for a year of time travel: the log alone is not enough without the data files, and vice versa.

### 5. Under the hood
Time travel to version *N* replays the log from the latest checkpoint at or before *N* forward. If the log JSON for early versions was cleaned up, versions between the old checkpoint and the retained entries become unreachable even though data files exist. Checkpoints are written periodically (every 10 commits in older protocol docs; configurable), and log cleanup only fires when a checkpoint is written — so log files can outlive their nominal retention on tables that rarely commit.

The 7-day default is not arbitrary: it must exceed the longest-running reader, writer or streaming query. A long query that planned against version *N* will still try to open version *N*'s files; if `VACUUM` has deleted them mid-run the query fails. Uncommitted files from an in-flight write also look "unreferenced" — with a tiny retention they can be deleted and the commit then corrupts the table.

### 6. Performance and design implications
- Storage cost: frequently rewritten tables accumulate stale files quickly; vacuum on a schedule (daily/weekly).
- Run `OPTIMIZE` regularly: fewer, larger files means fewer files to vacuum and a faster file listing.
- Extra retention costs storage and file-listing time, not read speed; log retention is nearly free (small JSON files).
- Measure with `DESCRIBE DETAIL` (`numFiles`, `sizeInBytes`) and `DESCRIBE HISTORY` metrics before and after.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `VACUUM t` | delete stale files older than threshold | scheduled maintenance |
| `VACUUM t DRY RUN` | list candidates only | before first run or after changing retention |
| `VACUUM t RETAIN n HOURS` | override threshold for this run | only with `n` ≥ table threshold |
| `delta.deletedFileRetentionDuration` | data-file window | audit/time-travel requirements |
| `delta.logRetentionDuration` | log window | match to the data window |
| `retentionDurationCheck.enabled=false` | disables safety check | rarely; never with `RETAIN 0 HOURS` on a live table |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Short retention (7 days) — cost matters, churn is high | Streams or batch jobs can lag longer than the window |
| Long retention (months/year) — regulatory time travel needed | Table is rewritten daily at multi-TB scale: storage balloons |
| `RETAIN 0 HOURS` in dev/test to reclaim space fast | Any shared or production table: readers and writers break |

GDPR note: a logical `DELETE` does not erase data; the bytes remain in older files until `VACUUM` removes them after the window. Plan erasure SLAs around the retention period.

### 9. Common mistakes
- Setting only `deletedFileRetentionDuration` and forgetting the log property → history entries vanish at 30 days even though files remain → set both.
- Disabling the retention check and vacuuming with 0 hours → running queries fail or the table is corrupted → keep the check on, retain ≥ longest job.
- Storing streaming checkpoints inside the table directory under a name without a leading underscore → `VACUUM` deletes them → use `_checkpoints`.
- Assuming `DELETE` satisfies a "right to be forgotten" request → old files still readable via time travel → vacuum after the window.
- Never vacuuming → storage cost grows silently.

### 10. 🎯 Interview kit
**30-second answer:** Delta keeps old data files for time travel and concurrent readers. `VACUUM` physically deletes files that are no longer referenced and older than the retention threshold (7 days default). Logs are kept 30 days separately. Vacuuming limits how far back you can time travel.

**Structure a longer answer:** clarify (cost vs history vs compliance) → mechanism (referenced set, age threshold, skips `_` dirs, logs a VACUUM entry) → trade-offs (retention vs storage, safety check) → scenario (a year of audit history: set both properties, schedule vacuum, OPTIMIZE first).

**Likely follow-ups:**
- *Why not `RETAIN 0 HOURS`?* → breaks in-flight readers/writers and can corrupt on uncommitted files.
- *Does VACUUM delete the log?* → No; log cleanup is automatic at checkpoints.
- *How do you preview?* → `DRY RUN`.
- *How does it relate to GDPR?* → deletes are logical until vacuumed.

**Signals interviewers look for:** distinguishing the two retention clocks; knowing time travel depends on both; awareness of the safety check and streaming lag.

### 11. Check yourself
- [ ] Explain why data files and log files have different default retentions.
- [ ] Set up a table to support 90-day time travel and name every property involved.
- [ ] Describe what could go wrong with `RETAIN 0 HOURS` on a live table.
- [ ] Read `DESCRIBE HISTORY` output and find how many files a vacuum deleted.

**Related note:** [Recovering a Delta Table After VACUUM](<Recovering_After_VACUUM.md>) — what to do when time travel fails with `FileNotFoundException`.
<!-- explainer:end -->

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › VACUUM
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › VACUUM Warnings and Considerations
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — V
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Log File Retention
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › VACUUM Syntax and Examples
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Data File Retention
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Setting File Retention Duration Example
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — T › V

