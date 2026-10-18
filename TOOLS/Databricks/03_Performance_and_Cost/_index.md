---
id: "TOOLS/Databricks/03_Performance_and_Cost"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Performance and Cost Optimization on Databricks

**L3 Practitioner** · [↑ Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Performance and cost on Databricks are two sides of one discipline: read less data, process it with the right-sized engine for less time, and use monitoring to find the real bottleneck before spending on hardware.

### 1. The big picture
Every dollar spent is compute time. Faster jobs are cheaper jobs, up to the point where scaling stops paying. The levers span four layers: table layout (Delta optimisation), query/Spark behaviour (tuning), cluster configuration (sizing and pricing) and observability (monitoring and debugging). Working top-down — data first, hardware last — gives the biggest gains.

### 2. Core concepts and vocabulary
- **Data skipping / pruning** — reading fewer files.
- **Compaction and clustering** — layout for scans.
- **AQE, Photon** — runtime optimisation and native engine.
- **Skew, spill, shuffle** — core bottleneck patterns.
- **DBU** — billing unit.
- **Job compute, autoscale, spot** — cost levers.
- **Spark UI, query profile, system tables** — observability.

### 3. How it works, step by step
1. **Baseline**: record runtime, bytes read, shuffle, DBUs for the job.
2. **Layout**: check `DESCRIBE DETAIL` and file pruning; compact/cluster.
3. **Query**: inspect the plan; fix joins, skew, UDFs.
4. **Cluster**: choose node type and size by evidence; add autoscale/spot/auto-termination.
5. **Governance**: policies, tags and budgets so gains persist.
6. **Monitor**: alerts on duration and spend; weekly review of usage tables.
7. **Repeat** only on the largest cost items.

| Layer | Question | Lesson |
|---|---|---|
| Layout | Do queries read only what they need? | Delta Optimization on Databricks |
| Engine | Are joins, skew and partitions sane? | Spark Tuning on Databricks |
| Cluster | Is compute right-sized and cheap? | Cluster Sizing and Cost |
| Observability | Where does time go? | Monitoring and Debugging |

### 4. Worked example
A nightly job costs $120 and takes 3 hours.
- Spark UI: one stage = 80% of time; max task 40× median → hot key.
- Fix skew (AQE settings + null handling): stage drops from 2.4 h to 20 min.
- Table has 400k tiny files: `OPTIMIZE` + clustering on `order_date` cuts scan time by half.
- Cluster: switch from all-purpose to a job cluster with spot workers and autoscale.
- Result: 35 minutes, about $18; budget alert and tag policy added.

The order mattered: hardware changes alone would have left the skew intact.

### 5. Under the hood
Each lever acts at a different point: file statistics and layout limit I/O; AQE and Catalyst shape the plan; the cluster manager decides parallelism and price; the billing system aggregates DBU usage by SKU and tag. Gains compound because less I/O means fewer shuffles and shorter runtime, which means fewer DBUs.

### 6. Performance and design implications
- Always measure before and after on the same data volume.
- Optimise the top few cost drivers (Pareto), not everything.
- Automate maintenance (predictive optimization) and guardrails (policies).
- Re-check after data growth: yesterday's tuning may not hold.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `OPTIMIZE`, `CLUSTER BY` | layout | scan-heavy tables |
| AQE / broadcast / hints | plan tuning | joins and skew |
| Policies, tags, autoscale, spot | cost control | all clusters |
| Spark UI, query profile | diagnosis | any slow job |
| `system.billing.usage` | cost analysis | reviews |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Fix data/layout first | Layout is already healthy |
| Scale hardware | Bottleneck is skew or file count |
| Serverless | Need special network/library control |

### 9. Common mistakes
- Throwing hardware at slow jobs → cost without gain → diagnose first.
- Tuning without baselines → can't prove improvement → record metrics.
- One-off tuning, no monitoring → regression → alerts.
- Ignoring idle clusters → silent waste → auto-termination.
- Optimising small jobs while one giant job dominates spend → review usage first.

### 10. 🎯 Interview kit
**30-second answer:** Start with measurements, fix layout and plan issues (compaction, clustering, joins, skew), then right-size compute with job clusters, autoscaling, spot and auto-termination, and keep it that way with policies, tags and monitoring.

**Structure a longer answer:** baseline → data layer → engine layer → cluster layer → governance and monitoring → example with before/after.

**Likely follow-ups:** *Where do you start?* *Faster vs cheaper?* *How to prevent regressions?*

**Signals interviewers look for:** evidence-based, top-down approach.

### 11. Check yourself
- [ ] Walk through a before/after optimisation with numbers.
- [ ] Order the four layers and justify why.
- [ ] Choose three alerts to set.
- [ ] Identify when scaling hardware is correct.
<!-- explainer:end -->

## In this section (study in order)

1. [Cluster Sizing and Cost Control](<Cluster_Sizing_and_Cost/_index.md>) (L4 Advanced)
2. [Spark Tuning on Databricks](<Spark_Tuning_on_Databricks/_index.md>) (L4 Advanced)
3. [Delta Optimization on Databricks](<Delta_Optimization_on_Databricks/_index.md>) (L4 Advanced)
4. [Monitoring and Debugging Workloads](<Monitoring_and_Debugging/_index.md>) (L4 Advanced)

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Learning about Machine Learning and Graph Processing in Databricks › Section 2: Optimization Techniques
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 4: Data Transformation and ETL Processes › Optimizing Data Processing and Performance in Databricks
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Summary
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 8: Performance Tuning and Optimization › Overview of Key Performance Optimization Techniques in Databricks
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Designing a Spark cluster for machine learning workloads
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 4: Data Transformation and ETL Processes › Leveraging Databricks Runtime Configurations for Performance Improvements
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 4: Data Transformation and ETL Processes › Performance Tuning for Data Transformation Operations in Databricks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › 7. Performance: Selecting the Databricks Runtime version
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Big Data Analytics › Chapter 5: Big Data Analytics
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Big Data Analytics › Summary

