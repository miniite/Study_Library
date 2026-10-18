---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines/Ingestion_and_Auto_Loader"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Ingestion, Auto Loader and COPY INTO

**L4 Advanced** · [↑ Data Engineering Pipelines on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Auto Loader (`cloudFiles`) incrementally ingests new files from cloud storage into Delta, tracking what it has already loaded so you never write file-listing or bookkeeping code.

### 1. The big picture
Landing zones fill with JSON, CSV, Parquet or Avro files from upstream systems. Naively re-reading the whole folder is slow and costly; hand-built "processed files" tables are fragile. Auto Loader solves incremental file ingestion with exactly-once semantics, schema inference and evolution, and scales to millions of files. It is the standard way to load bronze tables on Databricks. Alternatives: `COPY INTO` (idempotent SQL batch loads) and streaming from message buses.

### 2. Core concepts and vocabulary
- **Auto Loader** — Structured Streaming source `format("cloudFiles")`.
- **Directory listing mode** — discovers files by listing the path (incremental listing optimised); simple setup.
- **File notification mode** — cloud events (queue/event service) announce new files; scales better for huge directories.
- **Checkpoint** — stores progress and a RocksDB state of ingested files.
- **Schema location** — directory where inferred schema and its evolution history are stored.
- **Schema evolution mode** — `addNewColumns` (default), `rescue`, `failOnNewColumns`, `none`.
- **Rescued data column** — `_rescued_data` captures fields that do not fit the schema.
- **`COPY INTO`** — SQL command loading new files idempotently, better for small/occasional batches.

### 3. How it works, step by step
1. Configure `readStream.format("cloudFiles")` with `cloudFiles.format` and a `cloudFiles.schemaLocation`.
2. Auto Loader infers the schema on the first run by sampling files and saves it.
3. New files are discovered (listing or notification) and recorded in the checkpoint's state, making ingestion idempotent.
4. Each micro-batch reads the new files and writes to the Delta target.
5. If a new column appears, the stream stops (in `addNewColumns`), the schema is updated, and a restart continues; with `rescue`, the extra data goes to `_rescued_data` instead.
6. Triggers: continuous, or `availableNow=True` for scheduled incremental batch.

### 4. Worked example
```python
from pyspark.sql import functions as F

(spark.readStream.format("cloudFiles")
   .option("cloudFiles.format", "json")
   .option("cloudFiles.schemaLocation", "/Volumes/main/landing/chk/orders_schema")
   .option("cloudFiles.schemaHints", "amount DECIMAL(12,2)")
   .load("/Volumes/main/landing/orders/")
   .withColumn("_source_file", F.col("_metadata.file_path"))
   .withColumn("_ingested_at", F.current_timestamp())
 .writeStream
   .option("checkpointLocation", "/Volumes/main/landing/chk/orders")
   .option("mergeSchema", "true")
   .trigger(availableNow=True)
   .toTable("main.bronze.orders"))
```
```sql
COPY INTO main.bronze.customers
FROM '/Volumes/main/landing/customers/' FILEFORMAT = CSV
FORMAT_OPTIONS ('header'='true') COPY_OPTIONS ('mergeSchema'='true');
```
Reading it: run the job daily; only files not seen before are loaded. `_metadata.file_path` records provenance. Re-running without new files does nothing.

### 5. Under the hood
File tracking uses RocksDB inside the checkpoint, keyed by file path (and optionally modification time), enabling millions of files. Directory listing mode uses lexical ordering for incremental listing; notification mode creates cloud resources (queues, subscriptions) automatically if permissions allow. Schema inference by default reads all columns as strings for JSON/CSV unless `inferColumnTypes` is on — a deliberate choice to avoid type conflicts; schema hints override columns. Backfill options (`cloudFiles.includeExistingFiles`) control whether pre-existing files are loaded.

### 6. Performance and design implications
- Prefer file notification mode for very large or deep directories.
- Bound micro-batches with `cloudFiles.maxFilesPerTrigger` / `maxBytesPerTrigger`.
- Land fewer, larger files upstream; thousands of tiny files slow ingestion.
- Keep schema and checkpoint locations stable and separate per stream.
- Use `availableNow` on a schedule to cut cost.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `cloudFiles.format` | source file type | always |
| `cloudFiles.schemaLocation` | stores inferred schema | always |
| `cloudFiles.inferColumnTypes` | infer real types | typed ingestion |
| `cloudFiles.schemaEvolutionMode` | handle new columns | per contract |
| `cloudFiles.useNotifications` | file notification mode | huge directories |
| `cloudFiles.maxFilesPerTrigger` | throttle | backfills |
| `COPY INTO` | idempotent SQL load | small/simple batches |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Auto Loader — continuous or frequent file arrivals, evolving schemas | Few, rare files (COPY INTO is simpler) |
| Notification mode — millions of files | You cannot grant event/queue permissions |
| `rescue` mode — keep ingestion flowing | Contract demands failing on drift |

### 9. Common mistakes
- Sharing a checkpoint between streams → corrupted state → one per stream.
- Deleting the schema location → inference restarts → keep it versioned.
- Expecting typed columns from JSON by default → all strings → set `inferColumnTypes` or hints.
- Cleaning/transforming heavily in bronze → lose raw → keep raw plus metadata.
- Not handling `_rescued_data` → silent data loss → monitor it.

### 10. 🎯 Interview kit
**30-second answer:** Auto Loader is a `cloudFiles` streaming source that discovers new files via listing or cloud notifications, tracks them in the checkpoint for exactly-once ingestion, and infers and evolves schemas, with a `_rescued_data` column for non-conforming fields.

**Structure a longer answer:** clarify volume/arrival → mechanism → schema handling → trigger and cost → compare COPY INTO.

**Likely follow-ups:** *listing vs notification?* → scale and permissions. *Schema drift?* → evolution modes. *Backfill?* → includeExistingFiles + rate limits.

**Signals interviewers look for:** idempotency, schema drift strategy.

### 11. Check yourself
- [ ] Write an Auto Loader bronze stream with `availableNow`.
- [ ] Choose between listing and notification mode.
- [ ] Explain `addNewColumns` vs `rescue`.
- [ ] Decide between Auto Loader and `COPY INTO`.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Incremental Data Ingestion
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Efficiency
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Comparison of Ingestion Mechanisms
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Auto Loader
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Data Ingestion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Successful Design Patterns › The Evolution of Ingestion
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Schema management
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Batch ingestion
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Best practices
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 3: Data Ingestion and Extraction › Choosing the Appropriate Data Ingestion Method

