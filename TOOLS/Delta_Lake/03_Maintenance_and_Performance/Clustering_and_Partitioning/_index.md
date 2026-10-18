---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/Clustering_and_Partitioning"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Partitioning, Z-Order and Liquid Clustering

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Partitioning splits data by directory, Z-order co-locates related values inside files, and liquid clustering replaces both with flexible, incremental, changeable clustering.

### 1. The big picture
Data skipping works only if rows with similar values live in the same files. Three tools shape that layout: **partitions** (hard directory boundaries), **Z-ORDER** (multi-column locality inside files, applied by OPTIMIZE) and **liquid clustering** (declare clustering keys; the engine maintains the layout incrementally).

### 2. Core concepts and vocabulary
- **Partition column** — values become directories; filters prune whole directories.
- **Cardinality** — number of distinct values; high cardinality makes poor partitions.
- **Z-order** — space-filling curve that interleaves bits of several columns.
- **Liquid clustering** — `CLUSTER BY (cols)`; clustering keys can change without rewriting history.
- **Clustering on write / OPTIMIZE** — new data clustered at write or during optimize.

### 3. How it works, step by step
1. Statistics (min/max per file per column) are recorded at write time.
2. A query with a filter compares the filter to each file's range and skips non-overlapping files.
3. Layout determines how many files overlap: random layout → few skipped; clustered → most skipped.
4. `OPTIMIZE … ZORDER BY` rewrites files so related values share files; liquid clustering does this per its keys incrementally.

### 4. Worked example
```sql
-- classic: coarse partition + z-order
CREATE TABLE events (ts TIMESTAMP, user_id BIGINT, kind STRING, dt DATE)
USING DELTA PARTITIONED BY (dt);
OPTIMIZE events ZORDER BY (user_id, kind);

-- modern
CREATE TABLE events2 (ts TIMESTAMP, user_id BIGINT, kind STRING)
USING DELTA CLUSTER BY (user_id, ts);
OPTIMIZE events2;                       -- incremental clustering
ALTER TABLE events2 CLUSTER BY (kind);  -- change keys later
```
A query filtering `user_id = 7` reads a handful of files instead of all.

### 5. Under the hood
Z-order is not incremental: each run re-clusters, and effectiveness drops past about 3–4 columns. It cannot be combined with liquid clustering and cannot change partition layout. Liquid clustering uses a Hilbert-curve-like layout, tracks which files are already clustered, and only rewrites unclustered ones; it supersedes partitioning and Z-order on supported runtimes. Clustering columns must have statistics collected (first 32 columns by default).

### 6. Performance and design implications
- Partitions: choose columns with under roughly thousands of values and at least ~1 GB per partition.
- Over-partitioning creates tiny files and slow listing.
- Liquid clustering handles skew and changing query patterns without rewrite projects.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `PARTITIONED BY` | Directory partitions | Time-based, large tables |
| `OPTIMIZE t ZORDER BY (c…)` | Z-order rewrite | Legacy runtimes |
| `CLUSTER BY (c…)` | Liquid clustering | New tables |
| `ALTER TABLE … CLUSTER BY` | Change keys | Query patterns shift |
| `delta.dataSkippingNumIndexedCols` | Stats columns | Wide tables |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Partitioning for retention/pruning by date | High-cardinality columns |
| Z-order on older runtimes | More than a few columns |
| Liquid clustering for new tables | Features unsupported by your engine |

### 9. Common mistakes
- Partitioning by user id → millions of directories → cluster instead.
- Z-ordering by columns without statistics → no benefit → check indexed columns.
- Never running OPTIMIZE after writes → layout decays → schedule it.

### 10. 🎯 Interview kit
**30-second answer:** Partitions prune directories, Z-order co-locates multiple columns within files, and liquid clustering maintains that layout incrementally and lets you change keys; all help data skipping.
**Likely follow-ups:** *Why not partition everything?* → small files. *Why liquid?* → flexible, incremental.
**Signals interviewers look for:** reasoning from cardinality and skipping.

### 11. Check yourself
- [ ] Pick partitions and clustering keys for a given table.
- [ ] Explain why layout drives skipping.
- [ ] Describe what changes when clustering keys are altered.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Cluster By
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Explanation
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Z-Ordering revisited
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Z-Ordering
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › ZORDER BY Considerations
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Lead by example
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Conclusion › I
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › Operations on Clustered Columns
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › Liquid Clustering
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 6: Data Modeling and Storage › Different Techniques for Partitioning Data

