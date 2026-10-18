---
id: "TOOLS/Databricks/03_Performance_and_Cost/Monitoring_and_Debugging"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Monitoring and Debugging Workloads

**L4 Advanced** · [↑ Performance and Cost Optimization on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Debugging Databricks performance means moving from symptom to cause with the Spark UI, query profile, cluster metrics and logs — looking for skew, spill, shuffle, small files and failed tasks.

### 1. The big picture
Slow or failing jobs have a small set of root causes. Monitoring tools show where time goes: which stage, which tasks, which operator. A systematic method — identify the slow stage, inspect task distribution, check the plan — beats random tuning.

### 2. Core concepts and vocabulary
- **Spark UI** — Jobs, Stages, Tasks, SQL/DataFrame, Storage, Executors tabs.
- **Query profile** — visual plan with time, rows and bytes per operator (SQL warehouses and notebooks).
- **Stage / task** — a stage is a set of parallel tasks separated by shuffles.
- **Skew** — a few tasks process far more data than the median.
- **Spill** — data written to disk when memory is insufficient.
- **Shuffle read/write** — data exchanged between stages.
- **GC time** — JVM garbage-collection overhead.
- **Cluster metrics** — CPU, memory, network, disk per node (Ganglia-style charts).
- **Driver/executor logs, event log** — error details.
- **System tables / audit** — job and query history.
- **Alerts** — notifications on failure, duration, spend.

### 3. How it works, step by step
1. **Locate the slow part**: job run page → longest stage in the Spark UI (or slowest operator in the query profile).
2. **Compare tasks**: check the task summary — max vs median duration and input size. Large gap = skew.
3. **Look for spill and GC**: "Spill (memory/disk)" and high GC indicate memory pressure.
4. **Check shuffle sizes** and partitions: too few → big tasks; too many → scheduling overhead.
5. **Read the plan**: join strategy (SortMerge vs Broadcast), partition/file pruning, scan bytes.
6. **Check infrastructure**: executors lost, spot reclaim, CPU idle (underused) or saturated.
7. **Fix and re-measure**: apply one change (broadcast, repartition, AQE, layout, bigger memory), compare runtime.

| Symptom | Likely cause | Fix |
|---|---|---|
| One straggler task | skewed key | AQE skew join, salting, filter nulls |
| Spill to disk | partitions too big/memory low | more partitions, memory-optimised nodes |
| Huge scan bytes | no pruning | layout/clustering, filters |
| Thousands of tiny tasks | small files | compaction |
| Stage failures/retries | executor loss, OOM | resize, check spot, fix skew |
| Driver OOM | `collect()`/big broadcast | avoid collect, limit |

### 4. Worked example
```python
df = spark.table("main.sales.orders").join(spark.table("main.sales.customers"), "customer_id")
df.groupBy("region").count().explain("formatted")    # inspect join type, scan filters
```
Findings in the UI: the join stage has 200 tasks; median 8 s but max 14 min, with the max task reading 30× more shuffle data → key `customer_id = NULL` dominates. Fix: filter or handle nulls separately; enable AQE skew join (`spark.sql.adaptive.skewJoin.enabled`, on by default). After the change max ≈ median and the stage drops from 15 to 2 minutes.

System-table query for history:
```sql
SELECT job_id, run_id, result_state, period_end_time - period_start_time AS duration
FROM system.lakeflow.job_run_timeline
WHERE result_state <> 'SUCCEEDED' AND period_start_time > current_date() - 7;
```

### 5. Under the hood
Each shuffle creates a stage boundary; tasks in a stage run in waves across executor cores, so the stage time equals the slowest task chain — hence stragglers dominate. AQE re-plans at runtime using shuffle statistics: coalescing partitions, converting sort-merge to broadcast joins, splitting skewed partitions. Memory is divided between execution (shuffles, joins) and storage (cache); insufficient execution memory spills. Photon operators appear in the plan with "Photon" labels, and unsupported operators fall back to the JVM engine, which can explain slow sections.

### 6. Performance and design implications
- Always inspect before tuning; change one thing at a time.
- Keep logs and event logs configured for post-mortems (cluster log delivery).
- Alert on duration regressions and failures, not just failures.
- Track key metrics: input bytes, shuffle bytes, spill, runtime — per job over time.
- Treat driver OOM and executor OOM separately.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `df.explain("formatted")` | physical plan | join/scan checks |
| Spark UI Stages/SQL tabs | task and plan metrics | root cause |
| Query profile | operator timing | SQL warehouse/notebook |
| `spark.sql.adaptive.enabled` & skew settings | runtime optimisation | defaults on |
| Cluster log delivery | persist logs | post-mortems |
| `system.lakeflow.*`, `system.query.history` | historical monitoring | trends |
| Job alerts | notifications | production |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Fix data layout first | Plan is fine but cluster undersized |
| Add memory/nodes | Skew or layout is the cause (hardware won't help) |
| Broadcast hint | Table too large for driver/executor memory |

### 9. Common mistakes
- Guessing instead of reading the UI → wrong fix → follow the symptom table.
- Averaging task times → hides stragglers → look at max/percentiles.
- Collecting large results to the driver → OOM → write to tables.
- Ignoring failed-then-retried tasks → hidden instability → check executor loss.
- Debugging only on a small sample → issue is skew at scale → test on representative data.

### 10. 🎯 Interview kit
**30-second answer:** Find the slowest stage in the Spark UI or query profile, compare max vs median task time for skew, check spill/GC, shuffle size and scan bytes, inspect the plan, and apply a targeted fix such as AQE skew handling, broadcast, compaction or resizing.

**Structure a longer answer:** symptom → UI path → hypothesis → fix → re-measure → alert so it doesn't recur.

**Likely follow-ups:** *Detect skew?* *Spill cause?* *Why is one task slow?*

**Signals interviewers look for:** methodical diagnosis.

### 11. Check yourself
- [ ] Diagnose skew from a stage summary.
- [ ] Map five symptoms to causes.
- [ ] Read a plan to confirm broadcast or file pruning.
- [ ] Set alerts for failures and slow runs.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Following the Spark UI
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Strategies for Monitoring Workflow Execution
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Understanding the Jobs section
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Data-based optimizations in Apache Spark › Managing data spills in Apache Spark
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Part 3 Spark Operations › Part 3: Spark Operations
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Spark components
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 5: Data Quality and Validation › Implementing Data Profiling and Monitoring in Databricks
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Custom metrics
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Questions
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Spark components › Spark executors

