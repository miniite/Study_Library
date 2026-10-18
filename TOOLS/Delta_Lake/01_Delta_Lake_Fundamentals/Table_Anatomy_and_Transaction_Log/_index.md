---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals/Table_Anatomy_and_Transaction_Log"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Anatomy of a Delta Table and the Transaction Log

**L4 Advanced** · [↑ Delta Lake Fundamentals](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A Delta table is a directory of immutable Parquet files whose membership is defined by an ordered log of JSON commits in `_delta_log/`; reading means replaying the log, writing means appending one atomic commit.

### 1. The big picture
If you list a Delta table's directory you see Parquet files — possibly many that are *not* part of the current table — and a `_delta_log` subfolder. The Parquet files are only storage; the log decides what the table contains. This separation is what lets Delta offer transactions on top of a store that only knows how to put and get whole files. It is the parent of three deeper topics: the commit protocol (atomicity), optimistic concurrency (isolation), and checkpoints (scaling the log).

### 2. Core concepts and vocabulary
- **`_delta_log/`** — folder with commit files `00000000000000000000.json`, `…01.json` … (20-digit zero-padded version).
- **Commit file** — newline-delimited JSON, one action per line.
- **Actions** — `metaData`, `protocol`, `add`, `remove`, `commitInfo`, `txn`, `cdc`, `domainMetadata`.
- **Checkpoint** — `<version>.checkpoint.parquet` holding the reconciled state at that version; `_last_checkpoint` points to the latest.
- **Tombstone** — a `remove` action: the file is logically deleted but may still exist physically.
- **Live files** — files added and not subsequently removed at a given version.
- **Data file naming** — `part-00007-<uuid>-c000.snappy.parquet`; the name carries no table meaning.

### 3. How it works, step by step
1. **Create/first write**: commit 0 contains `protocol`, `metaData` (schema as `schemaString`, partition columns, configuration, created time) and `add` entries.
2. **Append**: new `add` actions only.
3. **Delete/update**: `remove` for each rewritten file plus `add` for the replacement.
4. **Read latest**: find `_last_checkpoint`; read that checkpoint; list and read JSON commits after it; apply adds/removes in order; result is the set of live files; read them.
5. **Read old version**: do the same but stop at the requested version (time travel).

### 4. Worked example
```bash
cat _delta_log/00000000000000000001.json
```
```json
{"commitInfo":{"timestamp":1698765432000,"operation":"WRITE","operationParameters":{"mode":"Append"},"isolationLevel":"WriteSerializable","isBlindAppend":true}}
{"add":{"path":"part-00000-9f3c-c000.snappy.parquet","size":1042,"modificationTime":1698765431000,"dataChange":true,
        "stats":"{\"numRecords\":3,\"minValues\":{\"id\":5},\"maxValues\":{\"id\":7},\"nullCount\":{\"id\":0}}"}}
```
Read it as: this commit appended one file with three rows; `isBlindAppend: true` means it read nothing, which makes it conflict-free with most other writers; `stats` is what later powers data skipping.

### 5. Under the hood
The `add` action also stores `partitionValues`, `dataChange` (false for compaction, so streaming readers ignore rewrites) and optional `tags`/`deletionVector`. Replaying the log is a fold: the latest `add`/`remove` per path wins. The directory may contain orphan files from failed writers; they are harmless because no commit references them, and VACUUM eventually removes them. Because the log is just files, any engine that understands the spec can read the table.

### 6. Performance and design implications
- Cost of reading metadata grows with commits since last checkpoint, not with total history.
- Frequent tiny commits inflate log size; batch writes.
- `DESCRIBE DETAIL` and `DESCRIBE HISTORY` read only the log, so they are cheap even for huge tables.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE DETAIL` | Files, size, protocol, properties | Health check |
| `DESCRIBE HISTORY` | Commit list with metrics | Audit/debug |
| `delta.logRetentionDuration` | How long commit JSONs are kept (default 30 days) | Control time-travel horizon |
| `delta.checkpointInterval` | Commits per checkpoint (default 10) | Tuning log replay |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| You want metadata ops (count, schema, history) without scanning | You need row-level locking semantics |

### 9. Common mistakes
- Copying a table by copying only data files → missing log, empty table → copy the whole directory or use CLONE.
- Hand-editing log files → corruption → never.
- Assuming file count in directory equals table file count → includes tombstoned files.

### 10. 🎯 Interview kit
**30-second answer:** A Delta table is Parquet files plus a `_delta_log` of ordered JSON commits of add/remove actions; the current table is the replay of that log from the last checkpoint.

**Structure a longer answer:** clarify → core mechanism → trade-offs → close with a real scenario.

**Likely follow-ups:**
- *Why are removed files kept?* → Time travel and concurrent readers; VACUUM cleans up.
- *What is `dataChange=false`?* → Rewrite without logical change, e.g. OPTIMIZE.
- *Where is the schema?* → In the `metaData` action as a JSON string.

**Signals interviewers look for:** you can read a commit file.

### 11. Check yourself
- [ ] Given three commit files, list the live files at each version.
- [ ] Explain why orphan files in the directory are harmless.
- [ ] Describe what `isBlindAppend` implies for concurrency.
<!-- explainer:end -->

## In this section (study in order)

1. [Atomicity, Commits and the Delta Protocol](<Atomicity_and_Commit_Protocol/_index.md>) (L5 Expert)
2. [MVCC, Isolation and Optimistic Concurrency](<MVCC_and_Optimistic_Concurrency/_index.md>) (L6 Internals)
3. [Checkpoints and Scaling Table Metadata](<Checkpoints_and_Metadata_Scaling/_index.md>) (L6 Internals)

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › The Transaction Log at the File Level
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › The Single Source of Truth
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Understanding the Delta Lake Transaction Log at the File Level
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Conclusion
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › define path to Delta table\
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 2: Mastering Delta Tables in Databricks › Understanding Delta Lake's File Organization and Transaction Log
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Building Native Applications with Delta Lake › Writing data
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › The Transaction Log
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 2: Mastering Delta Tables in Databricks › Transaction Log in Delta Lake
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Viewing the Schema in the Transaction Log Entries

