---
id: "TOOLS/Delta_Lake/04_Streaming_with_Delta/Streaming_Options_and_foreachBatch"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Streaming Options and foreachBatch

**L4 Advanced** · [↑ Streaming with Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Streaming options control how much each micro-batch reads and where a stream starts, and `foreachBatch` lets each micro-batch run arbitrary batch code — most importantly `MERGE` upserts — against Delta.

### 1. The big picture
The built-in Delta sink only appends. Real pipelines need upserts, deduplication, writing to several targets, or calling APIs. `foreachBatch` solves this: Spark hands your function each micro-batch as a normal DataFrame plus a batch id, and you use the full batch API (`MERGE`, `DELETE`, multiple writes). Reader options complement this by shaping the input: rate limits, starting points and handling of upstream mutations.

### 2. Core concepts and vocabulary
- **Micro-batch** — a bounded chunk of the stream processed as one job.
- **`foreachBatch(func)`** — runs `func(batch_df, batch_id)` per micro-batch.
- **Batch id** — monotonically increasing id; a retried batch has the same id (basis for idempotency).
- **Rate limit** — `maxFilesPerTrigger` / `maxBytesPerTrigger` cap input per batch.
- **Starting position** — `startingVersion`, `startingTimestamp`.
- **Watermark** — event-time threshold for late data in stateful operations.
- **At-least-once inside foreachBatch** — a batch may re-run after failure, so writes must be idempotent.

### 3. How it works, step by step
1. Spark plans a micro-batch from the source (limited by the rate options).
2. It calls your function with the batch DataFrame and the batch id.
3. Inside, you perform batch operations: dedupe, `MERGE INTO`, write to extra sinks.
4. When the function returns, Spark commits offsets to the checkpoint.
5. On failure before that commit, the **same** batch is replayed with the same id → your code must tolerate re-execution.
6. Idempotency options: `MERGE` (naturally idempotent for a keyed upsert), or Delta's `txnAppId`/`txnVersion` write options so repeated writes of the same batch id are skipped.

### 4. Worked example
```python
from delta.tables import DeltaTable

def upsert(batch_df, batch_id):
    batch_df = batch_df.dropDuplicates(["id"])        # dedupe inside the batch
    (DeltaTable.forName(spark, "silver.customers").alias("t")
        .merge(batch_df.alias("s"), "t.id = s.id")
        .whenMatchedUpdateAll()
        .whenNotMatchedInsertAll()
        .execute())

(spark.readStream.format("delta")
   .option("maxFilesPerTrigger", 100)
   .option("startingVersion", 12)
   .table("bronze.customers")
   .writeStream
   .foreachBatch(upsert)
   .option("checkpointLocation", "/chk/silver_customers")
   .trigger(processingTime="1 minute")
   .start())
```
```python
# multi-target, idempotent write
def to_two(batch_df, batch_id):
    (batch_df.write.format("delta").option("txnAppId", "orders_job")
        .option("txnVersion", batch_id).mode("append").saveAsTable("silver.orders"))
    batch_df.groupBy("day").count().write.mode("append").saveAsTable("gold.daily")
```
Walk-through: every minute, up to 100 new bronze files become one batch, deduplicated and merged. If the cluster dies mid-merge, the batch is retried; the `MERGE` produces the same final state. In the second function, `txnVersion` makes the append skip if that batch id already committed — note it only protects the first write; the second needs its own guard.

### 5. Under the hood
`foreachBatch` provides at-least-once semantics for custom code; exactly-once emerges only when the writes are idempotent. Duplicates within a micro-batch (several changes for one key) cause `MERGE` to fail with "multiple source rows matched", which is why deduping first (keeping the latest by sequence) is the standard pattern.

Because the batch DataFrame is reused if you run several actions, call `batch_df.persist()` and `unpersist()` to avoid recomputing the source twice. Rate-limit options interact: when both file and byte limits are set, the batch stops at whichever hits first.

### 6. Performance and design implications
- Each batch runs a full `MERGE`: cost depends on target file layout; cluster/Z-order the target on the join key.
- Larger, less frequent batches amortise merge cost; tiny triggers cause many small files.
- Cache the batch if used more than once.
- Keep the function fast and deterministic; avoid per-row Python.
- Throttle backfills with `maxFilesPerTrigger`.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `foreachBatch(fn)` | per-batch batch API | upserts, multi-sink |
| `maxFilesPerTrigger` / `maxBytesPerTrigger` | cap batch input | backfills, stability |
| `startingVersion` / `startingTimestamp` | initial position | new consumers |
| `txnAppId` + `txnVersion` | idempotent Delta writes | non-MERGE appends in foreachBatch |
| `trigger(availableNow=True)` | drain then stop | scheduled jobs |
| `withWatermark` | late-data bound | aggregations/dedupe by event time |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Upsert/SCD/CDC apply logic | Plain append: use the built-in sink |
| Writing to multiple targets | You can't make the writes idempotent |
| Need custom batch API (DELETE, MERGE) | Latency demands record-at-a-time processing |

### 9. Common mistakes
- Non-idempotent writes in `foreachBatch` → duplicates on retry → use `MERGE` or `txnVersion`.
- No dedupe before `MERGE` → merge error on duplicate source keys → `dropDuplicates` / window to latest.
- Forgetting to persist when using the batch twice → double computation → `persist()`.
- No rate limit on a backfill → one gigantic batch → set `maxFilesPerTrigger`.
- Mutating global state in the function → wrong on retry → keep it pure.

### 10. 🎯 Interview kit
**30-second answer:** `foreachBatch` hands each micro-batch to your code as a regular DataFrame with a batch id, so you can `MERGE` into Delta or write to several sinks. Because a failed batch is retried with the same id, the code must be idempotent — `MERGE` or `txnAppId`/`txnVersion`. Options like `maxFilesPerTrigger` and `startingVersion` shape input.

**Structure a longer answer:** clarify (append vs upsert) → mechanism (batch id, checkpoint commit after function) → trade-offs (merge cost, idempotency) → scenario (CDC feed applied to silver).

**Likely follow-ups:**
- *Why dedupe before merge?* → duplicate matches fail.
- *Delivery guarantee?* → at-least-once unless idempotent.
- *Backfill safely?* → rate limits plus `availableNow`.

**Signals interviewers look for:** idempotency awareness and merge hygiene.

### 11. Check yourself
- [ ] Write a `foreachBatch` upsert with dedupe.
- [ ] Explain why a retried batch is safe or unsafe.
- [ ] Choose rate-limit options for a large backfill.
- [ ] Describe `txnAppId`/`txnVersion` use.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Idempotent writes
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Streaming Query Configurations
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Spark components › Spark executors
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › The query process log
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Python › Python\
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 6Extracting from Source and Loading to Bronze(#contents.xhtml_ch06a) (cont.)
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Questions
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Streaming fundamentals › The differences between stateless and stateful streaming
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Reading and writing data › Reading and writing CSV files
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 10SQL Analysis › CHAPTER 10SQL Analysis(#contents.xhtmlch10a)

