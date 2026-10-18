---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/Deletion_Vectors"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Deletion Vectors

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Deletion vectors record which rows in a Parquet file are deleted or updated in a small side bitmap, so DELETE/UPDATE/MERGE avoid rewriting the whole file.

### 1. The big picture
Copy-on-write is expensive when you change one row in a 1 GB file. With deletion vectors (DVs) Delta writes a compact bitmap that marks the row as removed; readers filter it out. The physical rewrite is deferred and batched into `OPTIMIZE` or `REORG`, trading write cost for a little read-time work.

### 2. Core concepts and vocabulary
- **Deletion vector** — Roaring bitmap of row indexes within one data file.
- **Merge-on-read** — apply deletes at read time (vs copy-on-write at write time).
- **`deletionVector` field** — on the `add` action, pointing to an inline or separate DV file.
- **`REORG TABLE … APPLY (PURGE)`** — rewrite files to physically drop DV-marked rows.
- **Reader/writer feature** — `deletionVectors` raises the protocol; old clients can't read.

### 3. How it works, step by step
1. `DELETE FROM t WHERE id = 5` finds files containing the row.
2. Instead of writing a new file, Delta writes a DV listing the row's position.
3. The commit replaces the file's `add` with one carrying the same path plus the DV.
4. Readers read the file and drop positions in the bitmap.
5. A later `OPTIMIZE` rewrites files with many deleted rows and clears the DV.

### 4. Worked example
```sql
ALTER TABLE orders SET TBLPROPERTIES ('delta.enableDeletionVectors' = true);

DELETE FROM orders WHERE order_id = 42;   -- writes a DV, not a new data file
DESCRIBE HISTORY orders;                   -- numDeletionVectorsAdded = 1

OPTIMIZE orders;                           -- applies DVs, compacts
REORG TABLE orders APPLY (PURGE);          -- force physical removal (e.g. GDPR)
```

### 5. Under the hood
The DV is stored inline (small) or in a `deletion_vector_<uuid>.bin` file beside the data. Updates are modelled as delete-DV plus new rows written to a new file, so UPDATE still writes the changed rows. A file's data stays on disk until purged and vacuumed — important for compliance deletes: the row is *logically* deleted but physically present until REORG + VACUUM. Photon/predictive I/O uses DVs efficiently; older readers must be upgraded first.

### 6. Performance and design implications
- Large speedups for sparse MERGE/DELETE on big files.
- Reads pay a small bitmap-filter cost; many DVs accumulate until OPTIMIZE.
- Enabled by default on new Databricks tables in recent runtimes; check protocol compatibility.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `delta.enableDeletionVectors` | Turn on DVs | Frequent small changes |
| `OPTIMIZE` | Compact and apply DVs | Scheduled maintenance |
| `REORG TABLE … APPLY (PURGE)` | Physically remove rows | Compliance deletes |
| `VACUUM` | Delete obsolete files | After purge |
| `DESCRIBE HISTORY` | DV metrics | Verify behaviour |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Sparse deletes/updates on large files | Readers on old protocol |
| Frequent small MERGEs | Table fully rewritten every run anyway |
| Compliance with REORG + VACUUM plan | You assume DELETE erased data physically |

### 9. Common mistakes
- Assuming DELETE removes data immediately → bytes remain → purge and vacuum.
- Enabling DVs while old readers exist → read failures → upgrade readers first.
- Never optimizing → read slowdown → schedule OPTIMIZE.

### 10. 🎯 Interview kit
**30-second answer:** Deletion vectors mark deleted rows in a per-file bitmap so DML avoids rewriting files; compaction later applies them.
**Likely follow-ups:** *Downside?* → read-time filtering, protocol upgrade. *GDPR?* → REORG PURGE then VACUUM.
**Signals interviewers look for:** merge-on-read vs copy-on-write tradeoff.

### 11. Check yourself
- [ ] Explain what a DELETE writes with DVs enabled.
- [ ] Describe how to physically remove a user's data.
- [ ] Name the compatibility risk.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Stepping Through Deletion Vectors
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Deletion Vectors
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Python
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Data-based optimizations in Apache Spark › Addressing the small file problem in Apache Spark
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Persisting and caching in Apache Spark › Unpersisting data

