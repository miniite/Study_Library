---
id: "TOOLS/Databricks/03_Performance_and_Cost/Delta_Optimization_on_Databricks"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Delta Optimization on Databricks

**L4 Advanced** · [↑ Performance and Cost Optimization on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** On Databricks, Delta performance comes from compact, well-clustered files and good statistics — delivered through OPTIMIZE, liquid clustering or Z-ordering, optimized writes, predictive optimization and caching.

### 1. The big picture
Query speed on a lakehouse is mostly about how many files and bytes are read. Streaming and frequent writes create small files; random data order defeats min/max skipping. Databricks adds automation on top of open Delta features so that layout stays healthy with little manual tuning.

### 2. Core concepts and vocabulary
- **Small-file problem** — many tiny files cause listing/open overhead and poor parallelism.
- **`OPTIMIZE`** — compacts files toward a target size (~1 GB by default).
- **Z-ORDER** — multi-dimensional clustering within files for skipping on several columns.
- **Liquid clustering** — flexible, incremental clustering declared with `CLUSTER BY`; replaces partitioning + Z-order for most new tables.
- **Optimized writes / auto compaction** — shuffle data at write time to produce right-sized files, compact small ones after writes.
- **Predictive optimization** — managed service that runs OPTIMIZE/VACUUM automatically for UC managed tables.
- **Data skipping** — file-level min/max statistics prune files.
- **Disk (delta) cache** — local SSD cache of remote Parquet data.
- **Deletion vectors** — mark rows deleted without rewriting files.
- **Bloom filter index** — probabilistic index for high-cardinality equality lookups.

### 3. How it works, step by step
1. Writes (especially streaming) create many small files.
2. Optimized writes reduce this at write time; auto compaction merges small files after commits.
3. `OPTIMIZE` (manual or predictive) rewrites small files into larger ones; with clustering it also reorders data by cluster keys.
4. The log records per-file min/max stats; queries with filters on clustered columns skip most files.
5. Disk cache keeps hot files on local SSD for repeated reads.
6. `VACUUM` later removes the replaced files.

| Technique | Helps | Cost |
|---|---|---|
| OPTIMIZE (compaction) | scans, planning | rewrite compute |
| Liquid clustering / Z-order | selective filters | clustering compute |
| Partitioning | very large low-cardinality data | small files if overdone |
| Optimized writes | fewer small files | write latency |
| Disk cache | repeated reads | SSD capacity |
| Deletion vectors | cheap updates/deletes | extra read-time handling |

### 4. Worked example
```sql
CREATE TABLE main.sales.orders (order_id BIGINT, customer_id BIGINT, order_date DATE, amount DECIMAL(12,2))
CLUSTER BY (order_date, customer_id);

ALTER TABLE main.sales.orders SET TBLPROPERTIES (
  delta.autoOptimize.optimizeWrite = true,
  delta.autoOptimize.autoCompact  = true);

OPTIMIZE main.sales.orders;                 -- clusters + compacts incrementally
ALTER TABLE main.sales.orders CLUSTER BY (order_date, region);   -- change keys without rewrite

-- legacy approach
OPTIMIZE main.sales.legacy ZORDER BY (customer_id);
```
Check `DESCRIBE DETAIL` before/after: `numFiles` falls and average file size rises; the query profile shows "files pruned" increasing when filtering on `order_date`.

### 5. Under the hood
Z-order maps multiple columns onto a space-filling curve and sorts files by it so each file covers a tight range in every Z-ordered column. It's rewritten whole each time. Liquid clustering uses a Hilbert-curve-like layout and clusters incrementally — only unclustered data is rewritten, and keys can change later. Stats are collected on the first 32 columns by default (`delta.dataSkippingNumIndexedCols`). Predictive optimization uses table usage signals to decide when maintenance is worthwhile.

### 6. Performance and design implications
- Choose clustering keys from common filter/join columns, ordered by selectivity; 1–4 keys.
- Don't partition tables under ~1 TB; never partition on high-cardinality columns.
- Keep file sizes large for scans, smaller for merge-heavy tables.
- Cache helps repeated reads, not first-time scans.
- Automate maintenance (predictive optimization) for managed tables.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `OPTIMIZE t [WHERE …]` | compaction/clustering | after heavy writes |
| `CLUSTER BY (cols)` | liquid clustering | new tables |
| `ZORDER BY` | legacy clustering | existing partitioned tables |
| `delta.autoOptimize.*` | write-time compaction | streaming/frequent writes |
| `ALTER SCHEMA … ENABLE PREDICTIVE OPTIMIZATION` | auto maintenance | managed tables |
| `delta.dataSkippingNumIndexedCols` | stats columns | wide tables |
| `VACUUM` | reclaim storage | regularly |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Liquid clustering — evolving query patterns | Existing Z-order/partition jobs work fine and migration cost is high |
| Partitioning — multi-TB date-based tables | Small tables |
| Optimized writes — streaming/append | Ultra-low latency writes |

### 9. Common mistakes
- Over-partitioning → millions of small files → clustering instead.
- Z-ordering by many columns → little benefit → 1–4 columns.
- Running OPTIMIZE without VACUUM → storage doubles → vacuum on schedule.
- Stats on the wrong columns for wide tables → no skipping → reorder/increase indexed columns.
- Relying on cache for cold queries → disappointing first run → fix layout.

### 10. 🎯 Interview kit
**30-second answer:** Fix layout: compact small files with OPTIMIZE or optimized writes, cluster on filter columns with liquid clustering (or Z-order), keep statistics on those columns, and let predictive optimization automate maintenance.

**Structure a longer answer:** diagnose (files, pruning) → compaction → clustering → write-time settings → maintenance/cost.

**Likely follow-ups:** *Z-order vs liquid clustering?* *Why not partition by customer?* *Deletion vectors?*

**Signals interviewers look for:** link between layout, stats and pruning.

### 11. Check yourself
- [ ] Convert a partitioned+Z-ordered table plan to liquid clustering.
- [ ] Read `DESCRIBE DETAIL` to judge file health.
- [ ] Explain data skipping in two sentences.
- [ ] Set up automated maintenance.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Databricks Delta Lake › Summary
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Databricks Delta Lake › Working with the OPTIMIZE and ZORDER commands
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Z-Order Optimize
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 8: Performance Tuning and Optimization › Utilizing Caching and Data Skipping for Faster Query Execution
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 6: Data Modeling and Storage › Strategies for Data compaction and Optimization in Databricks
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 8: Performance Tuning and Optimization › Strategies for Optimizing Complex Transformations and Joins
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Databricks Delta Lake › Learning about dynamic partition pruning
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › OPTIMIZE
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Z-Order Indexing

