---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/Performance_Objectives_and_Tuning"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Performance Objectives and Tuning Strategy

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta tuning starts by deciding whether you are optimising for data *producers* (write speed) or *consumers* (read speed), because most levers help one at the expense of the other.

### 1. The big picture
Before touching `OPTIMIZE`, Z-order or partitioning, decide the objective. A medallion architecture lets you answer differently per layer: bronze is tuned for fast, cheap ingestion; silver/gold are tuned for the queries consumers actually run. Tuning without a stated target usually means shuffling the pain from one side to the other.

This lesson is the strategy layer. The detailed tools are covered in sibling lessons: file compaction and layout, VACUUM and retention, table properties, and merge tuning.

### 2. Core concepts and vocabulary
- **Producer** — the pipeline writing data; cares about latency (time from receipt to committed) and throughput.
- **Consumer** — analyst, dashboard or ML job reading data; cares about query time and cost.
- **Point query** — fetches a few rows by key/filter; wants file skipping.
- **Range query** — scans a slice (e.g. a date range); wants partitioning/clustering on that column.
- **Aggregation** — scans many rows of few columns; wants columnar pruning and compact files.
- **Small-file problem** — many tiny files make reads slow (listing + open overhead) but make streaming writes fast.
- **Data skipping** — min/max stats per file in the log let the engine skip files that cannot match a filter.

### 3. How it works, step by step
1. **Characterise the consumers.** Classify the dominant queries: point, range or aggregate. Note the filter columns and how selective they are.
2. **Characterise the producers.** Which sources (files, CDC, message bus), what volume and arrival frequency, what SLA on freshness?
3. **Set an explicit target** per layer, e.g. "bronze commit < 1 min; gold dashboard query < 5 s".
4. **Pick levers** that match: write side — batch size, trigger interval, optimized writes; read side — compaction, Z-order/clustering, partition columns, stats columns.
5. **Measure** with `DESCRIBE DETAIL` (file count, size), `DESCRIBE HISTORY` (operation metrics), and the query plan's files-read / files-pruned numbers.
6. **Re-balance**: if reads improved but ingestion SLA broke, move compaction to a scheduled job rather than the write path.

| Objective | Typical levers | Cost |
|---|---|---|
| Max write throughput/low latency | larger micro-batches, append-only, minimal indexing, defer compaction | many small files |
| Max read performance | OPTIMIZE, Z-order/liquid clustering, partitioning on filter columns, stats | extra write/maintenance compute |
| Balanced | optimized writes + scheduled OPTIMIZE per layer | tuning effort |

### 4. Worked example
```sql
-- Diagnose: is the table suffering from small files?
DESCRIBE DETAIL sales.orders;          -- numFiles, sizeInBytes → avg file size

-- What did recent operations do?
DESCRIBE HISTORY sales.orders LIMIT 10; -- numAddedFiles, numRemovedFiles per op

-- Consumer-oriented fix for date-range + customer lookups
OPTIMIZE sales.orders ZORDER BY (customer_id);
```
Reading it: if `sizeInBytes / numFiles` is a few MB while the target is hundreds of MB, compaction will help readers. If `DESCRIBE HISTORY` shows streaming appends adding thousands of files per hour, schedule `OPTIMIZE` off the write path (or use auto-compaction) so the producer keeps its latency.

### 5. Under the hood
Delta's log stores per-file statistics (min, max, null count for the first N columns). A filter is first evaluated against those stats; only files that might match are opened. Layout therefore matters more than raw file size: sorted/clustered data gives tight min/max ranges and high skip rates, random data gives overlapping ranges and skips nothing. Partitioning prunes whole directories but multiplies file count if the column has high cardinality.

Writes pay for what reads gain: clustering requires a shuffle/sort, compaction rewrites files (producing new stale files that `VACUUM` must later remove).

### 6. Performance and design implications
- Prefer a few large files (hundreds of MB to ~1 GB) for read-heavy tables.
- Partition only on low-cardinality columns that appear in most filters; otherwise cluster/Z-order.
- Keep stats on the columns you filter by; wide tables with filters beyond the stats-indexed columns lose skipping.
- Tune per layer; do not apply the gold-layer recipe to bronze.
- Always compare before/after using files-read and runtime, not intuition.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE DETAIL` | file count, size, partitioning | first diagnostic |
| `DESCRIBE HISTORY` | per-operation metrics | spot write amplification |
| `OPTIMIZE [ZORDER BY]` | compaction and layout | read-heavy layers |
| optimized write / auto compaction (platform setting) | fewer small files at write time | streaming/frequent appends |
| `delta.dataSkippingNumIndexedCols` | how many columns get stats | wide tables |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Optimise reads: BI/ML consumers repeat selective queries | Ingest SLA is seconds and compaction would block it |
| Optimise writes: raw landing, replayable source | Many consumers query this layer directly |
| Separate layers with different goals (medallion) | One table must serve both extremes at scale |

### 9. Common mistakes
- Tuning without knowing the query pattern → wasted compute → collect top queries first.
- Over-partitioning (e.g. by user_id) → millions of tiny files → partition on date/region or use clustering.
- Running `OPTIMIZE` inside the streaming write path → latency spikes → schedule it.
- Z-ordering by too many columns → diminishing skipping → pick the 1–3 most selective.
- Forgetting `VACUUM` after heavy `OPTIMIZE` → storage doubles.

### 10. 🎯 Interview kit
**30-second answer:** First decide whether you optimise for producers or consumers. Writers want low latency and minimal layout work; readers want compact, well-clustered files for data skipping. Medallion layers let you tune each side separately, and you verify with table detail, history and plan metrics.

**Structure a longer answer:** clarify (SLAs, query types) → mechanism (stats-based skipping, compaction, clustering) → trade-offs (write amplification, small files) → scenario (streaming bronze + compacted gold).

**Likely follow-ups:**
- *Point vs range vs aggregate?* → different layout needs.
- *Why not always compact on write?* → latency and write amplification.
- *Partition or Z-order?* → low-cardinality filter vs high-cardinality filter.

**Signals interviewers look for:** structured thinking, measuring before tuning, awareness of the read/write tension.

### 11. Check yourself
- [ ] Classify three queries as point, range or aggregate and name the matching layout.
- [ ] Explain why small files help ingestion but hurt queries.
- [ ] Choose a tuning plan for bronze vs gold of the same dataset.
- [ ] Use `DESCRIBE DETAIL` to judge whether compaction is needed.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Performance Objectives
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Maximizing Write Performance
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Understanding the Organization's Vision and Data Strategy
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 8: Performance Tuning and Optimization › Identifying and Resolving Performance Bottlenecks

