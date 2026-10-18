---
id: "TOOLS/Databricks/03_Performance_and_Cost/Cluster_Sizing_and_Cost"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Cluster Sizing and Cost Control

**L4 Advanced** · [↑ Performance and Cost Optimization on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Databricks cost is DBUs plus cloud resources, and the biggest savings come from running less compute for less time: right-sized, ephemeral, tagged and policy-controlled.

### 1. The big picture
Spend scales with cluster size × runtime × price per hour. Most waste comes from idle clusters, over-provisioned nodes, interactive compute used for scheduled work, and unmanaged growth. Sizing is an empirical exercise: measure, adjust, and enforce guardrails so teams can't overspend by accident.

### 2. Core concepts and vocabulary
- **DBU (Databricks Unit)** — hourly unit of processing capability; the rate depends on compute type, tier and features.
- **Cloud cost** — VMs, disks, network, storage billed by the cloud provider (classic compute).
- **All-purpose vs jobs vs SQL vs serverless pricing** — different DBU rates; jobs compute is cheaper than all-purpose.
- **Autoscaling / auto-termination** — elasticity and idle shutdown.
- **Spot instances** — discounted preemptible VMs.
- **Photon** — higher DBU rate, often lower total cost via speed.
- **Cluster policy** — rules constraining configuration.
- **Tags** — key/values propagating to cloud billing for attribution.
- **System tables (`system.billing.usage`)** — queryable usage records.
- **Reserved / committed use** — discounts for committed spend.

### 3. How it works, step by step
1. **Measure the workload**: data volume, shuffle size, memory pressure, runtime (Spark UI, metrics).
2. **Pick node family**: memory-optimised for joins/caching, compute-optimised for CPU-bound, storage-optimised for spill-heavy, GPU for DL.
3. **Size the cluster**: start small, scale until runtime stops improving proportionally (cost-efficiency curve); 8–16 cores per worker is a common starting point.
4. **Choose elasticity**: autoscale for variable load; fixed for short, predictable jobs.
5. **Use cheaper capacity**: spot workers with on-demand driver; pools for faster start.
6. **Enforce guardrails**: policies (max workers, allowed types, mandatory tags, auto-termination).
7. **Attribute and review**: tag by team/project; query `system.billing.usage` weekly.

### 4. Worked example
```sql
SELECT usage_date, sku_name, custom_tags['team'] AS team,
       sum(usage_quantity) AS dbus
FROM system.billing.usage
WHERE usage_date >= date_sub(current_date(), 30)
GROUP BY ALL
ORDER BY dbus DESC;
```
```json
{ "autotermination_minutes": {"type": "range", "maxValue": 60, "defaultValue": 20},
  "autoscale.max_workers":  {"type": "range", "maxValue": 10},
  "custom_tags.team":       {"type": "fixed", "value": "analytics"} }
```
Reading it: the query shows which SKUs and teams burn DBUs; the policy caps scale, forces idle shutdown and stamps a team tag. Finding that all-purpose clusters dominate usage signals a move to job compute.

Cost model sketch: a 4-worker job taking 60 min vs an 8-worker job taking 32 min costs about the same in worker-hours (4.0 vs 4.3) but finishes sooner; going to 16 workers at 20 min (5.3 worker-hours) is faster but costlier — the knee of the curve decides.

### 5. Under the hood
Autoscaling requests nodes when tasks queue and releases idle ones; shuffle data on a node can delay scale-down. Spot nodes can be reclaimed, triggering task retries (shuffle recomputation) — fine for fault-tolerant batch, risky for long stages with large shuffles. Photon speeds up supported operators, lowering runtime enough to offset its higher DBU multiplier on scan/aggregate-heavy work. Serverless bills only active time with no cloud VM line item.

### 6. Performance and design implications
- Idle time is the top waste: always set auto-termination.
- Prefer many short ephemeral job clusters over a long-lived shared one for scheduled work.
- Tune the workload (file sizes, partitions, skew) before scaling hardware.
- Right-size SQL warehouses; scale clusters for concurrency, size for query complexity.
- Review costs regularly; set budget alerts.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Cluster policies | cap and standardise | all workspaces |
| `autotermination_minutes` | stop idle | interactive |
| Autoscale min/max | elasticity | variable load |
| Spot with fallback | discount | batch jobs |
| Tags | attribution | chargeback |
| `system.billing.usage` | usage analysis | reviews |
| Budgets/alerts | spend limits | governance |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Jobs compute / serverless for schedules | Interactive iteration (all-purpose, auto-terminate) |
| Spot — tolerant batch | Latency-critical or long shuffle stages |
| Bigger cluster, shorter run | Scaling no longer yields speedup |
| Photon — SQL/ETL scan-heavy | Python UDF-heavy work gets little benefit |

### 9. Common mistakes
- No auto-termination → idle cost → set limits in policy.
- Production on all-purpose clusters → higher DBU rate → jobs compute.
- Scaling hardware to fix skew or tiny files → wasted spend → fix the data/layout.
- No tags → unknown spenders → mandatory tags.
- Static oversized clusters "just in case" → autoscale or right-size.

### 10. 🎯 Interview kit
**30-second answer:** Cost = DBUs + cloud infrastructure. Reduce it with ephemeral job/serverless compute, auto-termination, autoscaling, spot workers, right-sized nodes, policies and tags, and verify with usage system tables.

**Structure a longer answer:** measure → size → elasticity → pricing levers → governance → review.

**Likely follow-ups:** *Bigger vs more nodes?* *When Photon pays off?* *Attribute costs?*

**Signals interviewers look for:** data-driven sizing and guardrails.

### 11. Check yourself
- [ ] Write a policy enforcing tags and idle shutdown.
- [ ] Find top-cost teams with system tables.
- [ ] Explain why more nodes isn't always cheaper.
- [ ] Decide spot vs on-demand for two jobs.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Using spot instances
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Learning about spot instances
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › 12. Reviewing the cluster configuration
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 9Machine Learning and Data Science › CHAPTER 9Machine Learning and Data Science(#contents.xhtmlch09a)
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › 4. Setting the cluster policy
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › 2. Initiating the cluster creation
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › 10. Configuring the driver node
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Spark components › Cluster modes
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 14Operations › CHAPTER 14Operations(#contents.xhtmlch14a)
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Types of questions › Configuration questions

