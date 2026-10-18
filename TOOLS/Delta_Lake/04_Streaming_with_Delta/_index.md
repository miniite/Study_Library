---
id: "TOOLS/Delta_Lake/04_Streaming_with_Delta"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Streaming with Delta Lake

**L3 Practitioner** · [↑ Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A Delta table can be both a streaming sink and a streaming source, which unifies batch and streaming on the same data with exactly-once guarantees and a change feed for downstream consumers.

### 1. The big picture
Traditional architectures kept separate batch and streaming copies of data (the Lambda pattern). Delta removes the need: Structured Streaming writes micro-batches to a Delta table with transactional commits, and the same table can be read in batch, queried interactively, or consumed as a stream. Because each micro-batch is one atomic commit, downstream readers never see a partial batch, and stream restarts are idempotent.

Three topics follow: *Delta as source and sink* (the mechanics and checkpoints), *streaming options and foreachBatch* (rate limiting, handling updates, multi-sink writes), and *Change Data Feed* (row-level changes between versions).

### 2. Core concepts and vocabulary
- **Structured Streaming** — Spark's incremental engine treating a stream as an unbounded table.
- **Checkpoint location** — directory where the query stores offsets and state to resume after failure.
- **Trigger** — how often micro-batches run (processing time, `availableNow`, continuous).
- **Source / sink** — where a stream reads from / writes to; Delta supports both.
- **foreachBatch** — hook that gives you each micro-batch as a DataFrame for custom logic such as MERGE.
- **Change Data Feed (CDF)** — optional per-table record of row-level inserts, updates and deletes.
- **Idempotent write** — a write that can be repeated without changing the result; Delta uses `txn` actions keyed by app id and batch id.

### 3. How it works, step by step
1. A stream writes a micro-batch: Parquet files then one commit including a `txn` action with the query id and batch id.
2. On restart after failure, Spark reads the checkpoint; if the batch was already committed (visible via `txn`), it is skipped — exactly-once.
3. A streaming read of a Delta table processes the table's initial snapshot, then each new commit's added files.
4. Rate-limit options bound how many files or bytes each batch takes.
5. If upstream rewrites files (UPDATE/DELETE/MERGE), a plain stream would see them as new data or fail; options decide whether to ignore them, skip those commits, or use CDF instead.

### 4. Worked example
```python
(spark.readStream.format("delta")
   .option("maxFilesPerTrigger", 100)
   .table("bronze_events")
 .writeStream.format("delta")
   .option("checkpointLocation", "/chk/silver_events")
   .outputMode("append")
   .trigger(availableNow=True)
   .toTable("silver_events"))
```
`availableNow` processes everything available then stops — a cheap incremental batch that still tracks progress in the checkpoint, ideal for scheduled jobs.

### 5. Under the hood
The source tracks a *reservoir version* and an *index within that version* as its offset. Stream and table use the log: a new commit becomes the next offset range. Combining many tiny commits into larger batches needs optimised writes and compaction on the sink to avoid a small-file explosion. CDF stores changed rows in `_change_data` files alongside normal data when needed, and derives inserts directly from `add` actions when not.

### 6. Performance and design implications
- Streaming sinks naturally produce small files; enable optimized writes/auto compaction or schedule OPTIMIZE.
- Choose trigger interval by latency need; longer intervals mean larger, fewer files.
- Use CDF instead of re-scanning a whole table to propagate updates and deletes.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `maxFilesPerTrigger` / `maxBytesPerTrigger` | Limit batch size | Backlog catch-up |
| `skipChangeCommits` | Ignore commits that only rewrite data | Source table gets UPDATE/DELETE |
| `ignoreDeletes` | Ignore partition-level deletes | Retention deletes upstream |
| `readChangeFeed` | Read row-level changes | Incremental downstream sync |
| `availableNow` trigger | Run to completion then stop | Scheduled incremental jobs |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Delta stream for ETL between medallion layers | Sub-second latency is required (use a message bus/Flink) |
| CDF for propagating deletes and updates | The table is append-only (plain streaming suffices) |

### 9. Common mistakes
- Deleting or changing the checkpoint directory → stream reprocesses or fails → treat it as part of the pipeline's state.
- Streaming from a table that is updated without `skipChangeCommits`/CDF → stream error → pick a strategy.
- VACUUM with retention shorter than stream lag → missing files → keep retention above worst-case lag.

### 10. 🎯 Interview kit
**30-second answer:** Delta provides transactional streaming sinks and sources; checkpoints plus `txn` actions give exactly-once; CDF exposes row-level changes for downstream consumers.

**Structure a longer answer:** clarify → core mechanism → trade-offs → close with a real scenario.

**Likely follow-ups:**
- *How is exactly-once achieved?* → Checkpointed offsets plus idempotent commits via `txn`.
- *What if the source gets updates?* → `skipChangeCommits` or CDF.
- *Why many small files from streaming?* → Frequent small commits; fix with optimised writes/compaction.

**Signals interviewers look for:** you connect streaming semantics to the log.

### 11. Check yourself
- [ ] Explain what a checkpoint contains and what breaks if you lose it.
- [ ] Choose a trigger and rate limit for a backlog scenario.
- [ ] Describe the columns `_change_type`, `_commit_version`, `_commit_timestamp` in CDF output.
<!-- explainer:end -->

## In this section (study in order)

1. [Delta as a Streaming Source and Sink](<Delta_as_Source_and_Sink/_index.md>) (L4 Advanced)
2. [Streaming Options and foreachBatch](<Streaming_Options_and_foreachBatch/_index.md>) (L4 Advanced)
3. [Change Data Feed](<Change_Data_Feed/_index.md>) (L4 Advanced)

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › Delta Lake and Structured Streaming
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Conclusion
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › Streaming Overview
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Sink
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Auto Loader and Delta Live Tables
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Streaming Data Manipulations in Python
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Chapter 7. Streaming In and Out of Your Delta Lake
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Streaming and Delta Lake
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Delta as Source

