---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/Data_Skipping_and_Statistics"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Data Skipping and File Statistics

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta stores per-file min/max/null-count statistics in the log so queries skip files that cannot match a filter without opening them.

### 1. The big picture
Reading less is the cheapest optimization. Each `add` action carries a `stats` JSON for the file (row count and, for the first N columns, min, max and null count). The planner compares predicates with these ranges and prunes files before any I/O.

### 2. Core concepts and vocabulary
- **Data skipping** — pruning files using statistics.
- **File statistics** — `numRecords`, `minValues`, `maxValues`, `nullCount` per column.
- **`dataSkippingNumIndexedCols`** — how many leading columns have stats (default 32).
- **`dataSkippingStatsColumns`** — explicit list of columns to index.
- **Selectivity** — fraction of files left after skipping.
- **Partition pruning** — separate mechanism using directory values.

### 3. How it works, step by step
1. On write, Delta computes stats for each file's indexed columns.
2. Stats are stored in the commit and later in checkpoints (also as structs).
3. Query planning extracts filter predicates (`=`, `<`, `>`, `IN`, `IS NULL`, `LIKE 'x%'`).
4. For each file, if predicate cannot be true within [min, max], the file is skipped.
5. Remaining files are read, with Parquet row-group filtering as a second layer.

### 4. Worked example
```sql
SELECT count(*) FROM events WHERE user_id = 1234;
-- Spark UI / plan: "number of files read: 3 of 920"

ALTER TABLE events SET TBLPROPERTIES (
  'delta.dataSkippingStatsColumns' = 'user_id,event_time,kind');
DESCRIBE DETAIL events;
```
After clustering by `user_id`, the same query reads a few files because each file's range is narrow.

### 5. Under the hood
Stats are only useful when file ranges don't overlap. Randomly distributed data gives wide min/max in every file, so skipping fails even with stats. Strings are truncated (about 32 characters) in min/max. Long text, binary and nested types are poor candidates. Collecting stats for many wide columns slows writes and bloats the log; excluding unqueried columns helps.

### 6. Performance and design implications
- Put frequently filtered columns in the first indexed columns or list them explicitly.
- Combine with Z-order/liquid clustering for effective ranges.
- Recompute stats after changing indexed columns: `ANALYZE TABLE … COMPUTE DELTA STATISTICS`.
- Check skipping using scan metrics (`files pruned`, `files read`).

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `delta.dataSkippingNumIndexedCols` | Number of stat columns | Wide schemas |
| `delta.dataSkippingStatsColumns` | Explicit stat columns | Targeted tuning |
| `ANALYZE TABLE … COMPUTE DELTA STATISTICS` | Recompute stats | After config change |
| `OPTIMIZE ZORDER` / `CLUSTER BY` | Improve ranges | Poor skipping |
| `DESCRIBE DETAIL` | Check numFiles | Baseline |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Index filter-heavy columns | Large string/JSON columns |
| Cluster to make ranges tight | Table is tiny |
| Fewer indexed columns for write speed | Unknown query patterns |

### 9. Common mistakes
- Filter column is column 50 of a wide table → no stats → reorder or list explicitly.
- Wrapping filter in a function (`WHERE date(ts)=…`) → stats unusable → filter on the raw column.
- Expecting skipping on unclustered data → no pruning → cluster.

### 10. 🎯 Interview kit
**30-second answer:** Each file's min/max/null counts are in the log; the planner skips files whose range can't satisfy the filter, which works best when data is clustered by the filter column.
**Likely follow-ups:** *Partitions vs stats?* → directory vs file level. *Why no skipping?* → overlapping ranges or non-indexed column.
**Signals interviewers look for:** link between layout, stats and I/O.

### 11. Check yourself
- [ ] Read file pruning from a query plan.
- [ ] Limit stats to chosen columns.
- [ ] Explain why random layout defeats skipping.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Performance Tuning Optimizing Your Data Pipelines with Delta Lake › Partition pruning and data skipping
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Performance Tuning › Data Skipping
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Building Native Applications with Delta Lake › File statistics
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Big Data Analytics › Learning column predicate pushdown
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 5: Data Quality and Validation › Multiple Choice Questions
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Building Native Applications with Delta Lake › Writing data
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Displaying the output
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 3: Data Ingestion and Extraction › Handling Unstructured and Semi-Structured data
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Printing first 5 records of the dataset › Printing first 5 records of the dataset\
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Questions

