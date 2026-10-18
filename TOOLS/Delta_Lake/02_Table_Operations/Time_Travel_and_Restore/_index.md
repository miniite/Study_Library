---
id: "TOOLS/Delta_Lake/02_Table_Operations/Time_Travel_and_Restore"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Time Travel, History and Restore

**L4 Advanced** · [↑ Working with Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Because Delta never edits files in place and the log records every commit, you can query any retained version by number or timestamp, and `RESTORE` the table to it.

### 1. The big picture
Each commit produces a new table version. Old Parquet files stay on storage until `VACUUM` removes them, so earlier snapshots can be reconstructed from the log. This gives audit, reproducible ML datasets, debugging ("what changed?") and fast undo of bad writes.

### 2. Core concepts and vocabulary
- **Version** — monotonically increasing integer per commit (0, 1, 2…).
- **`VERSION AS OF` / `TIMESTAMP AS OF`** — read a historical snapshot.
- **`DESCRIBE HISTORY`** — list commits: version, timestamp, operation, parameters, metrics.
- **`RESTORE`** — creates a *new* commit making the table match an old version.
- **Retention** — `delta.logRetentionDuration` (log) and `delta.deletedFileRetentionDuration` (data files).

### 3. How it works, step by step
1. Pick a version from `DESCRIBE HISTORY` or a timestamp.
2. Delta replays the log up to that version (using the nearest checkpoint).
3. The resulting file list is scanned; files added later are ignored.
4. For `RESTORE`, Delta computes the file difference and commits `add`/`remove` actions to match the target.
5. History keeps growing; the restore itself is a version.

### 4. Worked example
```sql
DESCRIBE HISTORY orders;               -- find the version before the bad DELETE
SELECT * FROM orders VERSION AS OF 12;
SELECT * FROM orders TIMESTAMP AS OF '2026-10-10 08:00:00';

RESTORE TABLE orders TO VERSION AS OF 12;
```
```python
spark.read.format("delta").option("versionAsOf", 12).load("/data/orders")
```
Diff two versions with `EXCEPT` to see which rows were lost.

### 5. Under the hood
Time travel works only while the needed data files still exist. `VACUUM` deletes files unreferenced by versions older than the retention (default 7 days), after which an old version fails with "file not found". Log files are cleaned at checkpoint time per log retention (default 30 days). `RESTORE` fails if required files were vacuumed. Time travel is not a backup: it lives in the same storage as the table.

### 6. Performance and design implications
- Longer retention means more storage cost and larger vacuum jobs.
- Time travel reads cost the same as normal reads of that snapshot.
- Timestamps resolve to the latest commit at or before that time.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE HISTORY t` | Commit audit | Incident analysis |
| `VERSION AS OF n` | Read old version | Debug/repro |
| `RESTORE TABLE t TO VERSION AS OF n` | Roll back | Bad write |
| `delta.deletedFileRetentionDuration` | Data retention | Need longer history |
| `delta.logRetentionDuration` | Log retention | Audit window |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Time travel for short-term undo/audit | Long-term compliance archive (use snapshots/clones) |
| `CLONE` at a version for durable copies | Relying on vacuumed history |
| Raising retention for ML reproducibility | Storage-constrained tables |

### 9. Common mistakes
- Running VACUUM with `RETAIN 0 HOURS` → history destroyed, readers break → keep default.
- Treating history as backup → data lost with storage → replicate or clone.
- Restoring and expecting streaming consumers to ignore it → restore appears as changes → plan downstream.

### 10. 🎯 Interview kit
**30-second answer:** Each commit is a version in the log and old files are kept until VACUUM, so you can read a past version by number or timestamp and RESTORE to it as a new commit.
**Likely follow-ups:** *Why did time travel fail?* → files vacuumed. *Is restore destructive?* → no, it adds a version.
**Signals interviewers look for:** link between VACUUM retention and time-travel window.

### 11. Check yourself
- [ ] Recover from an accidental DELETE using history and restore.
- [ ] Explain which settings bound time travel.
- [ ] Say why it is not a backup.

**Related note:** [Recovering a Delta Table After VACUUM](<../../03_Maintenance_and_Performance/VACUUM_and_Retention/Recovering_After_VACUUM.md>) — time travel fails once VACUUM has deleted the files.
<!-- explainer:end -->

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Conclusion
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Time Travel Under the Hood
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Rolling Back to Previous Versions
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Restoring via Timestamp
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Querying an Older Version of a Table
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Exploring Delta Time Travel
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Delta Lake Time Travel
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Querying Older Versions
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Retrieve older data based on version
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Chapter 6. Using Time Travel

