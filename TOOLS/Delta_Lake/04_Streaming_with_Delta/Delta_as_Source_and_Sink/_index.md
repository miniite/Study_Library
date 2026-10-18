---
id: "TOOLS/Delta_Lake/04_Streaming_with_Delta/Delta_as_Source_and_Sink"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Delta as a Streaming Source and Sink

**L4 Advanced** · [↑ Streaming with Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A Delta table can be both the input and output of a Structured Streaming query: as a sink it gives exactly-once appends, as a source it streams newly committed data, unifying batch and streaming on one table.

### 1. The big picture
Classic lambda architectures keep separate batch and streaming stores. With Delta, the same table is read and written by both. The transaction log supplies atomic commits (so readers never see half a micro-batch) and a versioned order of changes (so a stream can resume exactly where it left off). Chained streams — bronze → silver → gold — each treat the previous Delta table as their source.

### 2. Core concepts and vocabulary
- **Structured Streaming** — Spark's micro-batch (or continuous) engine; treats a stream as an unbounded table.
- **Sink** — where the stream writes; for Delta, `format("delta")` with `outputMode("append")` (or `complete`/`update` through `foreachBatch`).
- **Source** — `readStream.format("delta")`; each micro-batch reads files added since the last processed version.
- **Checkpoint** — directory storing progress (offsets) and state so the query can restart.
- **Exactly-once** — each input record is reflected once in the output despite retries, via idempotent commits recorded with the query id and batch id.
- **Trigger** — when micro-batches fire: processing-time interval, `availableNow` (process all available then stop), or `once`.

### 3. How it works, step by step
**Delta as sink**
1. Each micro-batch writes Parquet files for its rows.
2. Delta commits them with one log entry that also records the stream's `txn` (appId + batchId).
3. If the job retries a batch that already committed, Delta sees the same batchId and skips it — giving exactly-once.

**Delta as source**
1. On start the stream records the table version it is at (or begins at `startingVersion`/timestamp).
2. Each micro-batch reads the files added by commits after the last processed version.
3. Rate limiters (`maxFilesPerTrigger`, `maxBytesPerTrigger`) cap batch size.
4. The checkpoint stores the processed version/index, so restarts continue without gaps or duplicates.

### 4. Worked example
```python
bronze = (spark.readStream.format("cloudFiles")           # or any streaming source
          .option("cloudFiles.format", "json").load("/landing/orders"))

(bronze.writeStream.format("delta")
   .option("checkpointLocation", "/chk/bronze_orders")
   .outputMode("append")
   .trigger(availableNow=True)
   .toTable("bronze.orders"))

silver = (spark.readStream.table("bronze.orders")
          .filter("amount > 0")
          .withColumnRenamed("cust", "customer_id"))

(silver.writeStream
   .option("checkpointLocation", "/chk/silver_orders")
   .toTable("silver.orders"))
```
What happens: the first query appends new files to `bronze.orders`, one commit per micro-batch. The second query sees each commit as new input and appends cleaned rows to `silver.orders`. Meanwhile a batch `SELECT` on either table always sees a consistent committed snapshot.

### 5. Under the hood
A Delta streaming source is **append-oriented**: it expects upstream commits that only add data. If an upstream commit contains updates or deletes (files removed and rewritten), the stream fails by default because rewritten files would look like duplicate inserts. Options: `ignoreDeletes` (skip pure deletes of whole partitions), `ignoreChanges` (re-emit rewritten files — you must handle duplicates) or, better, `readChangeFeed` for explicit row-level changes. Newer runtimes use `skipChangeCommits` to ignore update/delete commits entirely.

Checkpoints are tied to the query and source. Do not share them between queries, and changing the source table or key logic usually requires a fresh checkpoint.

### 6. Performance and design implications
- Each micro-batch is a commit and creates files → frequent small triggers create many small files; use longer triggers, optimized writes, or scheduled `OPTIMIZE`.
- `availableNow` trigger on a schedule gives streaming semantics with batch-like cost.
- Use `maxFilesPerTrigger`/`maxBytesPerTrigger` to avoid giant first batches when backfilling.
- Streaming reads rely on the log, not directory listing, so cost does not grow with table size.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `readStream.format("delta")` / `spark.readStream.table()` | streaming source | chain layers |
| `writeStream.format("delta")` / `.toTable()` | streaming sink | ingest |
| `checkpointLocation` | progress + exactly-once | always |
| `startingVersion`, `startingTimestamp` | begin from a point | new consumer |
| `maxFilesPerTrigger`, `maxBytesPerTrigger` | batch size | backfill, throttling |
| `ignoreDeletes`, `ignoreChanges`, `skipChangeCommits` | tolerate non-append upstream commits | upstream is updated |
| `trigger(availableNow=True)` | process all then stop | scheduled incremental jobs |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| One table serving batch and streaming | Upstream table is frequently updated/deleted (needs CDF) |
| Incremental ETL on a schedule (`availableNow`) | Sub-second latency is required (consider a message bus) |
| Chaining medallion layers | Many tiny triggers without compaction |

### 9. Common mistakes
- No checkpoint, or sharing one → duplicates or errors → one checkpoint per query.
- Storing checkpoints inside the table path without `_` prefix → `VACUUM` deletes them → use a separate path.
- Streaming from a table that gets `MERGE`/`UPDATE` → stream fails or re-emits rows → use CDF or `skipChangeCommits`.
- Tiny triggers → thousands of small files → lengthen trigger, compact.
- Changing query logic but reusing the old checkpoint → inconsistent state → new checkpoint (and backfill plan).

### 10. 🎯 Interview kit
**30-second answer:** As a sink, Delta gives exactly-once appends because each micro-batch commit records the stream id and batch id. As a source, a stream reads files added by new commits and tracks progress in a checkpoint. It's append-oriented; for updates and deletes you use change data feed.

**Structure a longer answer:** clarify (latency, update patterns) → mechanism (log commits, txn ids, checkpoint) → trade-offs (small files, upstream mutations) → scenario (bronze→silver→gold with `availableNow`).

**Likely follow-ups:**
- *What if upstream does an UPDATE?* → stream fails unless handled via options/CDF.
- *How is exactly-once achieved?* → idempotent commit keyed by batchId.
- *Why `availableNow`?* → incremental batch semantics.

**Signals interviewers look for:** understanding of append-only source assumption and checkpoint discipline.

### 11. Check yourself
- [ ] Build a two-stage stream across Delta tables.
- [ ] Explain how a retried micro-batch avoids duplicates.
- [ ] Choose between `ignoreChanges` and `readChangeFeed`.
- [ ] Say where checkpoints must (not) live.
<!-- explainer:end -->

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › Write the stream to the output location, maintain\
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Python
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Managing streams
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Output Modes
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 6Extracting from Source and Loading to Bronze(#contents.xhtml_ch06a) (cont.)

