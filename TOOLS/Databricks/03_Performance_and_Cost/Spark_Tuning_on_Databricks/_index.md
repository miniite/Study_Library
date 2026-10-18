---
id: "TOOLS/Databricks/03_Performance_and_Cost/Spark_Tuning_on_Databricks"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Spark Tuning on Databricks

**L4 Advanced** · [↑ Performance and Cost Optimization on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Spark tuning on Databricks is mostly letting AQE and Photon do their work, then fixing the few things they can't: join strategy, skew, partition counts, memory, UDFs and data layout.

### 1. The big picture
Modern Databricks runtimes ship with good defaults: Adaptive Query Execution, Photon, auto-optimised shuffle. Manual tuning matters when a specific stage is slow or failing. The goal is to reduce data read, avoid unnecessary shuffles, balance work across tasks and keep memory under control.

### 2. Core concepts and vocabulary
- **AQE** — runtime re-optimisation: coalesces shuffle partitions, switches join strategy, splits skewed partitions.
- **Shuffle partitions** — `spark.sql.shuffle.partitions` (default 200; "auto" with AQE on Databricks).
- **Broadcast join** — small table sent to all executors; no shuffle of the big side.
- **Sort-merge join** — both sides shuffled and sorted; default for large-large.
- **Skew** — uneven key distribution.
- **Salting** — adding a random suffix to spread a hot key.
- **Predicate/column pruning** — reading only needed files and columns.
- **Caching** — keep a DataFrame in memory/disk (`cache()`), or the disk cache for remote data.
- **Repartition vs coalesce** — shuffle to N partitions vs reduce without full shuffle.
- **UDF** — user code; Python UDFs are slow, pandas/Arrow UDFs better, built-ins best.
- **Photon** — vectorised native engine.

### 3. How it works, step by step
1. **Reduce input**: filter early, select needed columns, rely on Delta data skipping and partition/cluster pruning.
2. **Pick join strategy**: broadcast dimensions (< ~100s of MB; threshold `spark.sql.autoBroadcastJoinThreshold`), let AQE convert when stats allow, use hints otherwise.
3. **Right-size partitions**: aim for roughly 100–200 MB per shuffle partition; let AQE coalesce.
4. **Handle skew**: AQE skew-join, or isolate hot keys / salt.
5. **Avoid expensive patterns**: `distinct` on large data, wide `collect_list`, cross joins, Python row UDFs.
6. **Manage memory**: choose memory-optimised nodes for big joins; avoid caching things used once.
7. **Write well**: control output file counts (optimized writes, coalesce on small outputs).
8. **Verify** with the Spark UI and compare runtime.

### 4. Worked example
```python
from pyspark.sql import functions as F

orders = spark.table("main.sales.orders").where("order_date >= '2026-09-01'") \
              .select("order_id", "customer_id", "amount")
cust   = spark.table("main.sales.customers").select("customer_id", "segment")

res = (orders.join(F.broadcast(cust), "customer_id")           # avoid shuffling orders
             .groupBy("segment").agg(F.sum("amount").alias("revenue")))

# Salting a hot key (when AQE skew handling is insufficient)
n = 16
big = events.withColumn("salt", (F.rand() * n).cast("int"))
small = dims.crossJoin(spark.range(n).withColumnRenamed("id", "salt"))
joined = big.join(small, ["key", "salt"])
```
Reading it: filters and column selection shrink the scan, the broadcast avoids a big shuffle, and salting spreads a hot key over 16 tasks at the cost of replicating the small side 16×.

Replace a Python UDF:
```python
# slow
udf_upper = F.udf(lambda s: s.upper() if s else None)
# fast
df.withColumn("name", F.upper("name"))
```

### 5. Under the hood
Catalyst turns logical plans into physical ones using rules and statistics; cost-based decisions need table/column stats (`ANALYZE TABLE … COMPUTE STATISTICS`; Delta also keeps file stats). AQE collects exact shuffle map-output sizes at stage boundaries and re-plans downstream stages. Tungsten manages off-heap, binary data; whole-stage code generation fuses operators. Python UDFs serialise rows between JVM and Python, which dominates cost; Arrow-based pandas UDFs batch the transfer. Photon bypasses the JVM for supported operators.

### 6. Performance and design implications
- Prefer built-in SQL functions over UDFs; Photon accelerates them.
- Avoid over-caching; unpersist when done.
- Keep joins on same-typed keys to avoid casts that block pushdown.
- Don't set `shuffle.partitions` too high for tiny data or too low for huge data; rely on AQE.
- Use `OPTIMIZE`/clustering so scans read less.
- Broadcasting too large a table causes driver/executor OOM.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `spark.sql.adaptive.enabled` | AQE | keep on |
| `spark.sql.shuffle.partitions` | shuffle width | when AQE isn't enough |
| `spark.sql.autoBroadcastJoinThreshold` | auto broadcast size | dimension joins |
| `broadcast()`, `/*+ SHUFFLE_HASH */` hints | force strategy | known data sizes |
| `repartition(n, col)` / `coalesce(n)` | partition control | before write/join |
| `ANALYZE TABLE … COMPUTE STATISTICS` | stats for planner | cost-based decisions |
| `cache()` / `unpersist()` | reuse | repeated use of same data |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Broadcast — one side small | Both sides large |
| Salting — severe hot key | AQE already fixes it |
| Cache — DataFrame reused multiple times | Used once; memory pressure |
| `repartition` — balance before expensive step | Extra shuffle outweighs benefit |

### 9. Common mistakes
- Hard-coding `shuffle.partitions=2000` for all jobs → tiny tasks on small data → use AQE.
- Python UDFs for simple logic → slow → built-ins.
- Caching everything → memory eviction → cache selectively.
- Broadcast hint on a large table → OOM → check size.
- Tuning before reading the UI → wasted effort.

### 10. 🎯 Interview kit
**30-second answer:** Keep AQE and Photon on, reduce data read via pruning, broadcast small tables, handle skew with AQE or salting, avoid Python UDFs, right-size partitions and use memory-appropriate nodes — verified in the Spark UI.

**Structure a longer answer:** read less → join strategy → partitions and skew → memory/UDF → measure.

**Likely follow-ups:** *Broadcast vs sort-merge?* *What does AQE do?* *Repartition vs coalesce?*

**Signals interviewers look for:** causal reasoning, not rule-lists.

### 11. Check yourself
- [ ] Rewrite a slow UDF with built-ins.
- [ ] Choose join strategies for three table-size combinations.
- [ ] Explain salting and its cost.
- [ ] List three things AQE adjusts at runtime.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Spark Core › Summary
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Spark Core › Chapter 7: Spark Core
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Spark Core › Dynamically coalescing shuffle partitions
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — What this book covers
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 8: Performance Tuning and Optimization › Techniques for Optimizing Data Shuffling and Data Serialization
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Apache Spark™ on Databricks
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Spark Core › Understanding shuffle partitions
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Spark Core › Dynamically optimizing skew joins
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Explain the optimized query plan › Memory management and tuning
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — What is Spark SQL › Performance and scalability

