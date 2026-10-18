---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals/Table_Anatomy_and_Transaction_Log/MVCC_and_Optimistic_Concurrency"
level: 6
type: "curriculum"
curriculum: "lakehouse"
---

# MVCC, Isolation and Optimistic Concurrency

**L6 Internals** · [↑ Anatomy of a Delta Table and the Transaction Log](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta gives readers a stable versioned snapshot (MVCC) and lets writers proceed without locks, checking for conflicts only at commit time (optimistic concurrency) and retrying or failing if another commit touched what they depend on.

### 1. The big picture
Many jobs write to and read from the same table at once. Locking the table would serialise everything; unprotected writes would corrupt it. Delta chooses **multiversion concurrency control**: files are immutable, each commit produces a new version, and readers keep working on the version they started with. Writers assume no conflict, do their work, and validate at commit.

### 2. Core concepts and vocabulary
- **MVCC** — multiple versions of the table coexist; reads never block writes.
- **Snapshot isolation (for readers)** — a query sees one version for its entire duration.
- **Optimistic concurrency control (OCC)** — writers don't lock; they detect conflicts when committing.
- **Read set / write set** — files a transaction read and files it adds/removes.
- **Conflict** — a concurrent winning commit changed files in the read set, or removed files the loser also wants to remove.
- **Isolation level** — `Serializable` (strictest) or `WriteSerializable` (default): the latter allows some reorderings of blind appends.
- **Blind append** — an insert that reads nothing in the table; almost never conflicts.
- **Retry** — after a conflict check passes, the loser re-commits at the next version.

### 3. How it works, step by step
1. Transaction starts at version *N* (its snapshot) and records what it reads.
2. It writes new data files.
3. It tries to create commit *N+1*. If successful, done.
4. If another writer already created *N+1*, Delta loads that commit and checks compatibility with the current transaction.
5. If no conflict → rebase onto the new version and try *N+2* (repeat as needed).
6. If conflict → fail with an exception (`ConcurrentAppendException`, `ConcurrentDeleteReadException`, `ConcurrentDeleteDeleteException`, `MetadataChangedException`, etc.); application retries or fixes design.

| Writer A | Writer B | Result |
|---|---|---|
| append | append | both succeed |
| append | update disjoint partitions | succeed |
| update/delete/merge touching same files | same | one fails |
| append into a partition | delete read of that partition | may fail (Serializable) |
| anything | schema/metadata change | may fail |

### 4. Worked example
```python
# Two jobs updating different partitions at the same time
spark.sql("""
  MERGE INTO sales t USING upd s
  ON t.id = s.id AND t.region = 'EU'      -- explicit partition predicate
  WHEN MATCHED THEN UPDATE SET *""")
# Job B does the same for region = 'US'
```
Because each job's predicate pins its read set to different partitions, their file sets are disjoint and both commit. Remove the `region` predicate and each merge's read set covers the whole table, so after the first commit the second sees files it read were modified and raises `ConcurrentAppendException`/`ConcurrentDeleteReadException`. Fix: add the predicate (and partition or cluster on `region`), or serialise the jobs.

Retry wrapper:
```python
for attempt in range(3):
    try:
        run_merge(); break
    except Exception as e:
        if "Concurrent" in str(e) and attempt < 2: continue
        raise
```

### 5. Under the hood
Conflict detection is based on log actions: the winning commit's `add`/`remove` lists are compared with the loser's read set (from its table scans, narrowed by predicates) and write set. Row-level conflict detection (e.g. deletion vectors/row tracking in newer versions) can reduce false conflicts but file-level is the baseline. Reads at snapshot isolation stay consistent because files referenced by a version remain until `VACUUM` removes them — another reason long-running queries need retention longer than their runtime.

Appending streams and batch updates to the same table mostly coexist; the risk lies in overlapping update/delete/merge or in concurrent schema changes.

### 6. Performance and design implications
- Partition or cluster so concurrent writers touch disjoint files, and put those columns in the merge condition.
- Keep transactions short; a long-running writer is more likely to find its read set stale.
- Prefer appends over updates where possible.
- Avoid parallel `OPTIMIZE` on the same files as heavy updates (they conflict).
- Retry with jitter; log conflict rates.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `delta.isolationLevel` | `Serializable`/`WriteSerializable` | stricter correctness vs concurrency |
| Merge condition with partition predicate | narrows read set | parallel merges |
| `DESCRIBE HISTORY` | see conflicting commits | diagnose |
| Retry logic | handle `Concurrent*Exception` | production jobs |
| Deletion vectors / row tracking | finer-grained conflicts (newer protocol) | high-contention tables |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Many appenders, occasional updaters (OCC shines) | Many writers update the same rows constantly (conflict storms) |
| WriteSerializable default for throughput | Application relies on strict serial ordering → Serializable |
| Partitioned writers on disjoint slices | Single hot partition updated by everyone |

### 9. Common mistakes
- Merges without partition predicates running in parallel → constant conflicts → add predicates.
- Treating a conflict exception as a bug rather than a signal → add retry/serialise.
- Running `OPTIMIZE` concurrently with updates on the same partition → failures → schedule apart.
- Long queries with short retention → files vacuumed mid-read → retain longer than the longest query.
- Believing readers block writers (or vice versa) → they don't.

### 10. 🎯 Interview kit
**30-second answer:** Delta uses MVCC: immutable files and numbered versions give readers snapshot isolation. Writers are optimistic — they write data, then try to commit; if someone else committed first, Delta checks whether the changes conflict and either rebases and retries or throws a concurrent-modification exception.

**Structure a longer answer:** clarify (workload mix) → mechanism (read/write sets, conflict check) → trade-offs (isolation level, contention) → scenario (parallel merges by region).

**Likely follow-ups:**
- *Do readers block?* → No.
- *Which operations conflict?* → overlapping update/delete/merge, metadata changes.
- *How to reduce conflicts?* → partitioning, predicates, short transactions.

**Signals interviewers look for:** concrete knowledge of exception types and mitigation.

### 11. Check yourself
- [ ] Explain snapshot isolation for a long-running query.
- [ ] Give two scenarios that conflict and two that don't.
- [ ] Rewrite a merge so parallel jobs avoid conflicts.
- [ ] Compare Serializable and WriteSerializable.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Multiversion Concurrency Control (MVCC) File and Data Observations
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Snapshot isolation for reads
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — T › V
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Building Native Applications with Delta Lake › Concurrency with S3-compatible stores

