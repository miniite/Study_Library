---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals/Table_Anatomy_and_Transaction_Log/Atomicity_and_Commit_Protocol"
level: 5
type: "curriculum"
curriculum: "lakehouse"
---

# Atomicity, Commits and the Delta Protocol

**L5 Expert** · [↑ Anatomy of a Delta Table and the Transaction Log](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A Delta commit is atomic because it becomes visible only when a single, numbered log file is created in one atomic "put-if-absent" step — data files written before that point are invisible until the log entry lands.

### 1. The big picture
Object stores can't atomically write many files, and a failed job can leave half its output behind. Delta solves this by separating *writing data* from *publishing it*. Data files are written freely under the table directory; they only count once a JSON commit file naming them appears in `_delta_log/`. Creating that file either succeeds completely or doesn't happen, so the table moves from version *N* to *N+1* all at once, or not at all.

### 2. Core concepts and vocabulary
- **Commit** — one JSON file `_delta_log/000…N.json` holding a list of actions.
- **Actions** — `add`, `remove`, `metaData`, `protocol`, `txn`, `commitInfo`, `cdc`.
- **Version** — the number of the latest commit; the table state is the sum of actions up to it.
- **Put-if-absent** — storage primitive: create a file only if it doesn't exist; fails if another writer created it first.
- **Logical vs physical delete** — a `remove` action hides a file; the bytes remain until VACUUM.
- **Orphan file** — data file written but never committed (writer failed).
- **Log store** — Delta's abstraction over each storage system's way of providing atomic, ordered log writes.

### 3. How it works, step by step
1. The writer reads the current version *N* (its snapshot).
2. It writes new Parquet data files to the table directory (not yet part of the table).
3. It builds the commit: `add` actions for new files with stats, `remove` actions for replaced files, plus `commitInfo`.
4. It tries to atomically create `N+1.json`.
5. **Success** → the version is published; readers who list the log see all of the changes together.
6. **Failure (file exists)** → another writer won; this writer runs conflict checking against the winning commit(s) and either retries at *N+2* or aborts (see optimistic concurrency).
7. If the writer dies before step 4, nothing is visible; leftover data files are orphans, cleaned by `VACUUM`.

### 4. Worked example
```python
spark.range(0, 1000).write.format("delta").save("/tmp/t")                    # version 0
spark.range(1000, 2000).write.format("delta").mode("append").save("/tmp/t")  # version 1
```
```bash
ls /tmp/t/_delta_log
# 00000000000000000000.json   00000000000000000001.json
head -c 600 /tmp/t/_delta_log/00000000000000000001.json
```
The second file contains `commitInfo` (operation `WRITE`, mode `Append`) and `add` entries with `path`, `size`, `modificationTime`, `dataChange: true` and per-column stats. Delete one data file's reference by running `DELETE` and the next commit holds a `remove` for it plus an `add` for the rewritten file — both in the same JSON, so no reader can see one without the other.

### 5. Under the hood
Atomic visibility depends on the storage system:
- HDFS, Azure ADLS, GCS: native atomic rename or create-if-absent.
- S3 historically had no put-if-absent, so a single-cluster log store or an external locking service (e.g. DynamoDB) was used; newer S3 conditional writes can provide it directly. Multi-cluster writes on S3 without such coordination can lose commits.

Isolation level: readers use snapshot isolation (the version they planned on); writers default to **WriteSerializable** where conflicts are detected by checking whether the files they read or changed were touched by concurrent commits. Durability comes from the cloud store's own durability; consistency from schema/protocol checks at commit.

Commit files are tiny; durability of each depends on the single create call. Because the log is ordered by file name, version numbers form a total order of table history.

### 6. Performance and design implications
- Each commit is one small object write — cheap; frequent tiny commits though create many log files (mitigated by checkpoints).
- More concurrent writers means more conflict retries; avoid many writers hitting the same files/partitions.
- Atomicity covers one table only; multi-table transactions are not provided.
- Failed jobs leave orphan files costing storage until vacuumed.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE HISTORY` | shows commits, operations, metrics | audit and debugging |
| `_delta_log/*.json` | raw commits | learning, forensic debugging |
| `VACUUM` | remove orphan/stale files | cleanup after failures |
| `delta.isolationLevel` | `Serializable` vs `WriteSerializable` | stricter or looser conflicts |
| S3 log-store config (DynamoDB / conditional writes) | multi-cluster safety | S3 deployments with several writers |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| You rely on all-or-nothing writes to lake storage | Storage lacks atomic create and has multiple writers (misconfigure → lost commits) |
| WriteSerializable (default) for throughput | You need strict serialisability (set Serializable) |

### 9. Common mistakes
- Assuming a failed job leaves the table partially updated → it doesn't; data files are orphaned instead → vacuum, don't repair.
- Multi-cluster S3 writes without a coordination service → commit overwritten → configure DynamoDB log store or use conditional writes.
- Editing or deleting log files by hand → corrupt table → never touch `_delta_log`.
- Expecting cross-table transactions → each table commits independently.
- Reading Parquet files directly instead of via the log → sees stale/uncommitted files.

### 10. 🎯 Interview kit
**30-second answer:** Writers put data files down first, then atomically create the next numbered JSON in `_delta_log`. Only that log file makes the changes visible, so commits are all-or-nothing. If two writers race for the same version, only one wins and the other checks for conflicts and retries or fails.

**Structure a longer answer:** clarify (object-store limitation) → mechanism (data first, log last, put-if-absent) → trade-offs (conflicts, storage-specific coordination) → scenario (job dies mid-write; concurrent appends).

**Likely follow-ups:**
- *What if the writer crashes?* → invisible orphan files.
- *How does S3 matter?* → needs put-if-absent or a lock service.
- *Isolation level?* → snapshot reads; WriteSerializable writes.

**Signals interviewers look for:** the "log is the source of truth" idea and storage atomicity details.

### 11. Check yourself
- [ ] Describe the ordered steps of a commit and where atomicity comes from.
- [ ] Explain what happens when two writers target version N+1.
- [ ] Locate and interpret the actions in a commit file.
- [ ] Explain why S3 needs special handling for multi-cluster writes.
<!-- explainer:end -->

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › How the Transaction Log Implements Atomicity
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Breaking Down Transactions into Atomic Commits
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Update scenario
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Separation Between Logical Action and Physical Reaction
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 15Tips, Tricks, Troubleshooting, and Best Practices › CHAPTER 15Tips, Tricks, Troubleshooting, and Best Practices(#contents.xhtmlch15a)

