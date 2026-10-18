---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Delta Lake Fundamentals

**L3 Practitioner** · [↑ Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta Lake is an open table format that adds a transaction log on top of ordinary Parquet files in object storage, turning a pile of files into a reliable, versioned, ACID table.

### 1. The big picture
A classic data lake is just files in folders. It is cheap and flexible, but it has no transactions: a job that fails halfway leaves half-written output, two writers can corrupt each other, readers can see partial results, and you cannot update or delete a single row without rewriting files by hand. A data warehouse solves those problems but couples storage to a proprietary engine and handles unstructured or very large data poorly. The **lakehouse** idea is to keep open files on cheap storage *and* add the warehouse guarantees through a metadata layer. Delta Lake is that metadata layer.

Physically a Delta table is a directory containing two things: immutable **Parquet data files**, and a `_delta_log/` folder with an ordered series of JSON commit files (plus periodic Parquet checkpoints). The log — not the directory listing — defines which files are in the table at any version. Everything else Delta offers follows from that one design choice: atomic commits, snapshot reads, time travel, schema enforcement, scalable metadata, and safe concurrent writers.

This area has five topics. *Why Delta Lake* explains the problem it solves. *Anatomy and the transaction log* shows how commits work, and its children go into the commit protocol, optimistic concurrency and checkpoints. *Protocol and table features* covers versioning of the format itself. *Getting started* shows how to run it. *The ecosystem* covers engines and connectors beyond Spark.

### 2. Core concepts and vocabulary
- **Delta table** — a directory of Parquet files plus a `_delta_log/` transaction log.
- **Transaction log (DeltaLog)** — the ordered record of every change since the table was created; the single source of truth.
- **Commit / version** — one atomic JSON file in the log; each commit produces a new table version (0, 1, 2 …).
- **Action** — a line inside a commit: `add` (file now in table), `remove` (file no longer in table), `metaData` (schema, partitioning, properties), `protocol` (reader/writer requirements), `commitInfo` (who/what/when), `txn` (idempotent-stream bookkeeping).
- **Snapshot** — the set of files that make up the table at one version, computed by replaying the log.
- **Checkpoint** — a Parquet file summarising the full table state at a version so readers need not replay every JSON commit.
- **Optimistic concurrency control** — writers proceed without locks and check for conflicts at commit time.
- **Table feature** — a named capability (deletion vectors, column mapping …) that a table opts into and that raises the protocol requirements.

### 3. How it works, step by step
1. A writer creates new Parquet files in the table directory (never modifying existing ones).
2. It prepares a commit listing `add` actions for new files and `remove` actions for files they replace.
3. It tries to atomically create the next numbered JSON file (e.g. `00000000000000000007.json`). If the file already exists, someone else committed first.
4. On conflict the writer re-reads the new commits, checks whether they logically conflict with its own changes, and either retries or fails.
5. A reader loads the latest checkpoint, replays JSON commits after it, and obtains the list of live files; it then reads only those Parquet files.

Because step 3 is a single atomic create, a commit is all-or-nothing, and readers never see half a transaction.

### 4. Worked example
```python
df = spark.range(0, 5)
df.write.format("delta").save("/tmp/demo")              # version 0
spark.range(5, 8).write.format("delta").mode("append").save("/tmp/demo")  # version 1

from delta.tables import DeltaTable
DeltaTable.forPath(spark, "/tmp/demo").delete("id = 2")  # version 2
```
```bash
ls /tmp/demo/_delta_log
# 00000000000000000000.json  00000000000000000001.json  00000000000000000002.json
```
Version 2's JSON contains a `remove` for the Parquet file that held id 2 and an `add` for a rewritten file without that row. The old file is still on disk, which is exactly why `spark.read.format("delta").option("versionAsOf", 1)` still works.

### 5. Under the hood
Parquet files are immutable, so every UPDATE, DELETE or MERGE is *copy-on-write*: affected files are rewritten and the log swaps old for new. Deletion vectors (a later feature) allow marking rows deleted without rewriting. The log is compacted into checkpoints (by default every 10 commits) so state reconstruction cost stays bounded. On object stores that lack atomic put-if-absent, a commit coordinator or log-store implementation supplies the atomicity guarantee.

### 6. Performance and design implications
- Reads need to list and read the log, not list every data file — much faster than directory listing on huge tables.
- Many tiny commits create many small JSON files and many small Parquet files; compaction (OPTIMIZE) and checkpoints keep this in check.
- File-level statistics in `add` actions enable data skipping.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE HISTORY t` | Lists commits with operation and user | Audit, find a version |
| `DESCRIBE DETAIL t` | Shows size, file count, protocol | Health check |
| `VERSION AS OF n` | Reads an older snapshot | Debug, reproduce |
| `delta.checkpointInterval` | Commits between checkpoints | Tune very hot tables |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| You need ACID, updates/deletes or time travel on a lake | Data is write-once and never changed and read by one tool only |
| Multiple engines and streaming + batch share a table | Extremely high-frequency single-row transactional workloads (use an OLTP database) |

### 9. Common mistakes
- Treating the folder as the table and deleting Parquet files by hand → corrupt table → always use SQL/API or VACUUM.
- Writing to the same table from non-Delta tools → bypasses the log → use Delta-aware writers only.
- Never running maintenance → small-file explosion → schedule OPTIMIZE and VACUUM.

### 10. 🎯 Interview kit
**30-second answer:** Delta Lake stores data as Parquet and adds a JSON transaction log that records every add/remove of files; readers replay the log to get a consistent snapshot, writers use optimistic concurrency, giving ACID, time travel and schema enforcement on a data lake.

**Structure a longer answer:** clarify → core mechanism → trade-offs → close with a real scenario.

**Likely follow-ups:**
- *How does Delta get atomicity on object storage?* → Single atomic creation of the next numbered log file.
- *What happens on concurrent writers?* → Optimistic concurrency, conflict check, retry or fail.
- *Does an UPDATE modify a Parquet file?* → No; new file written, old one removed in the log.

**Signals interviewers look for:** you separate data files from log, know checkpoints, and can explain why files are immutable.

### 11. Check yourself
- [ ] Draw a table directory after three commits and say which actions each JSON contains.
- [ ] Explain how a reader reconstructs a snapshot using a checkpoint.
- [ ] Explain why time travel works even after a DELETE.
<!-- explainer:end -->

## In this section (study in order)

1. [Why Delta Lake: Warehouses, Lakes and Lakehouses](<Lakehouse_and_Delta_Origins/_index.md>) (L4 Advanced)
2. [Anatomy of a Delta Table and the Transaction Log](<Table_Anatomy_and_Transaction_Log/_index.md>) (L4 Advanced)
3. [Protocol Versions and Table Features](<Protocol_and_Table_Features/_index.md>) (L4 Advanced)
4. [Installing and Running Delta Lake](<Getting_Started/_index.md>) (L4 Advanced)
5. [The Delta Ecosystem: Connectors, Kernel and UniForm](<Ecosystem_and_Interoperability/_index.md>) (L4 Advanced)

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — The Evolution of Data Architectures › Delta Lake
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › Regular Parquet conversion
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › The Delta Lake Format
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › The Delta Lake Transaction Log
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Delta Lake Transaction Log
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 2: Mastering Delta Tables in Databricks › Transaction Log in Delta Lake
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Read operation by Bob
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Delta Transaction Protocol
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Open table format conversion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Anatomy of a Delta Lake Table

