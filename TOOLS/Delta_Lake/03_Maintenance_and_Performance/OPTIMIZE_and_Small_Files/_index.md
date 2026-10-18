---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/OPTIMIZE_and_Small_Files"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# OPTIMIZE, Compaction and the Small-File Problem

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Frequent small writes produce many tiny files that slow every read; OPTIMIZE (or write-time optimizations) compacts them into files near the target size.

### 1. The big picture
Each task writes at least one file, so streaming micro-batches, high-cardinality partitions and trickle appends yield thousands of KB-sized files. Each file means a listing entry, a log entry, an open and a footer read. Compaction is rewriting many small files into fewer big ones (target around 1 GB by default for OPTIMIZE, 128 MB–256 MB for auto compaction).

### 2. Core concepts and vocabulary
- **Small-file problem** — read overhead dominated by metadata and open costs rather than data.
- **OPTIMIZE** — bin-packing compaction, commits as `remove` small + `add` large.
- **Optimized write** — shuffle before write to produce fewer, larger files.
- **Auto compaction** — small post-write compaction triggered automatically.
- **`delta.targetFileSize`** — desired output size.
- **dataChange = false** — compaction commits don't change logical data, so streams ignore them.

### 3. How it works, step by step
1. OPTIMIZE lists live files and groups those below the size threshold per partition.
2. Each group is bin-packed to approach the target size.
3. Executors read and write the combined files in parallel.
4. One commit removes old files and adds new ones with `dataChange=false`.
5. Old files remain until VACUUM, so concurrent readers and time travel are unaffected.

### 4. Worked example
```sql
-- before: 4,800 files averaging 3 MB
OPTIMIZE events WHERE event_date >= '2026-10-01';
-- metrics: numFilesRemoved 4800, numFilesAdded 14

ALTER TABLE events SET TBLPROPERTIES (
  'delta.autoOptimize.optimizeWrite' = 'true',
  'delta.autoOptimize.autoCompact'   = 'true');
VACUUM events;   -- delete the replaced files after retention
```

### 5. Under the hood
OPTIMIZE is idempotent: files already near target are skipped, so rerunning is cheap. It runs in its own transaction and does not block writers; a conflicting concurrent DELETE of the same files may cause the OPTIMIZE to fail and retry. Optimized write adds a shuffle at write time (slower writes, better files), while auto compaction runs after the write on the same cluster. Partition design determines the ceiling: a partition with 10 MB of data can never compact beyond 10 MB.

### 6. Performance and design implications
- Run OPTIMIZE on recent partitions (`WHERE`) rather than the whole table.
- Schedule after ingestion windows; compaction costs compute.
- Prefer fewer partitions and larger target size for big scans, smaller for point lookups with selective filters.
- Watch `numFiles` in `DESCRIBE DETAIL` and average file size as health metrics.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `OPTIMIZE t [WHERE …]` | Compact files | Scheduled maintenance |
| `delta.autoOptimize.optimizeWrite` | Larger files at write | Streaming/many writers |
| `delta.autoOptimize.autoCompact` | Post-write compaction | Low-ops tables |
| `delta.targetFileSize` | Size goal | Tuning |
| `VACUUM` | Remove old files | After compaction |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Optimized write for streaming ingestion | Latency-critical ingestion path |
| Scheduled OPTIMIZE for batch tables | Already well-sized files |
| Smaller target for selective lookups | Large analytic scans |

### 9. Common mistakes
- Compacting the whole table nightly → huge cost → limit with `WHERE`.
- Forgetting VACUUM → storage doubles → follow with VACUUM.
- Over-partitioning → cannot compact across partitions → fix design.

### 10. 🎯 Interview kit
**30-second answer:** Small files slow reads through listing, log and open overhead; OPTIMIZE bin-packs them into larger files in a single non-blocking commit, and optimized write/auto-compaction prevent the problem.
**Likely follow-ups:** *Does OPTIMIZE affect readers?* → no. *Why still many files?* → partition granularity.
**Signals interviewers look for:** you can quantify before/after and tie it to partitioning.

### 11. Check yourself
- [ ] Diagnose a small-file table from `DESCRIBE DETAIL`.
- [ ] Choose between optimized write and scheduled OPTIMIZE.
- [ ] Explain why VACUUM must follow.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Using OPTIMIZE to Fix the Small File Problem
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Databricks Delta Lake › Using Auto Optimize
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Databricks Delta Lake › Understanding optimized writes
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › Compact Files
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › OPTIMIZE considerations
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › File sizes
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Creating the small file problem
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Data-based optimizations in Apache Spark › Addressing the small file problem in Apache Spark
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 14Operations › CHAPTER 14Operations(#contents.xhtmlch14a)
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Optimizations in Apache Spark › Rule-based optimization

