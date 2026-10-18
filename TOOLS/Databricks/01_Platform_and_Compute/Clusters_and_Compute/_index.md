---
id: "TOOLS/Databricks/01_Platform_and_Compute/Clusters_and_Compute"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Clusters, Pools and Serverless Compute

**L4 Advanced** · [↑ Databricks Platform, Workspace and Compute](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A Databricks cluster is a driver plus workers running a chosen runtime; you pick all-purpose vs job compute, fixed vs autoscaling size, and policies to balance speed, isolation and cost.

### 1. The big picture
Compute is where Databricks bills you. Choosing the right type and size, and making it shut down when idle, is the largest cost lever. The choices also determine isolation (who shares a cluster) and which governance features (Unity Catalog) are available.

### 2. Core concepts and vocabulary
- **Driver / worker** — driver plans and coordinates; workers run tasks.
- **All-purpose cluster** — interactive, shared, started manually; higher DBU price.
- **Job cluster** — created for a job run and terminated after; cheaper, isolated.
- **SQL warehouse** — compute for SQL/BI (classic, pro, serverless).
- **Serverless compute** — managed, instant start.
- **Single node** — driver only; for small work or ML on one machine.
- **Autoscaling** — min/max workers adjusted to load.
- **Auto-termination** — shut down after N idle minutes.
- **Access mode** — standard (shared) vs dedicated (single user); governs isolation and Unity Catalog support.
- **Cluster policy** — admin rules limiting size, runtime, tags, cost.
- **Pools** — pre-warmed idle instances to cut start time.
- **Spot instances** — cheaper preemptible workers.
- **DBU** — Databricks unit, the billing measure per hour.

### 3. How it works, step by step
1. Choose compute type: all-purpose for development, job/serverless for production, SQL warehouse for BI.
2. Pick runtime (LTS preferred), Photon on/off, node types (memory-, compute- or GPU-optimised).
3. Set size: fixed workers or autoscale range; spot for workers, on-demand driver.
4. Set access mode, auto-termination, libraries, init scripts, Spark config, tags.
5. Start: VMs are provisioned (minutes, or seconds from pools/serverless); the runtime boots.
6. Run work; autoscaling adds/removes workers; idle auto-termination stops billing.
7. Review usage in the Spark UI, metrics and system billing tables.

### 4. Worked example
```json
{
  "cluster_name": "etl-nightly",
  "spark_version": "15.4.x-scala2.12",
  "node_type_id": "Standard_E8ds_v5",
  "autoscale": {"min_workers": 2, "max_workers": 8},
  "autotermination_minutes": 20,
  "data_security_mode": "SINGLE_USER",
  "azure_attributes": {"availability": "SPOT_WITH_FALLBACK_AZURE"},
  "custom_tags": {"team": "data-eng", "env": "prod"}
}
```
Reading it: this job scales 2–8 memory-optimised workers, uses spot with on-demand fallback, terminates after 20 idle minutes and is tagged for cost attribution. For a production job the same spec would be embedded as a *job cluster* so it exists only during the run.

### 5. Under the hood
Autoscaling decisions use pending task counts and executor utilisation; upscaling takes minutes on classic compute and shrinking waits for idle executors with no shuffle data. Standard access mode isolates users via process/sandbox separation to share clusters safely under Unity Catalog; dedicated mode gives one principal full machine access. Spark executors sized per node; wide nodes with many cores increase shuffle per node but reduce network traffic. Pools keep VMs warm so only the Spark runtime boots.

### 6. Performance and design implications
- Right-size by workload: memory-optimised for joins/caching, storage-optimised for shuffle-heavy, GPU for deep learning.
- Many small clusters beat one giant shared one for isolation and cost clarity.
- Autoscaling helps variable load but not short jobs where startup dominates.
- Spot reduces cost 50–80% but risks preemption; keep driver on-demand.
- Use job clusters or serverless for scheduled work; all-purpose is for interactive.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Cluster policies | enforce limits and tags | governance and cost control |
| Autoscale min/max | elastic sizing | variable loads |
| Auto-termination | stop idle clusters | always for interactive |
| Pools | pre-warmed nodes | frequent short jobs |
| Access mode | isolation + UC support | per team security model |
| Init scripts / libraries | customise environment | dependencies |
| Spark config | tune executors, shuffle | specific jobs |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Job cluster/serverless for scheduled ETL | Interactive exploration needing persistent state |
| All-purpose shared for notebooks | Production pipelines (cost and noisy neighbours) |
| Spot workers | SLA-critical jobs without fallback |
| Large fixed cluster | Load varies widely (use autoscaling) |

### 9. Common mistakes
- No auto-termination → idle bills → set 10–30 min.
- Running prod jobs on all-purpose clusters → higher DBU and interference → job compute.
- Oversizing "to be safe" → waste → measure with Spark UI/metrics.
- Wrong access mode → Unity Catalog features unavailable → pick supported mode.
- Untagged clusters → no cost attribution → policies with required tags.

### 10. 🎯 Interview kit
**30-second answer:** A cluster is a driver plus workers on a Databricks Runtime. Use job clusters or serverless for production, all-purpose for interactive; enable autoscaling and auto-termination, use policies and tags for cost control, and choose access mode for isolation.

**Structure a longer answer:** clarify workload → compute type → sizing and spot → isolation and governance → monitoring and cost.

**Likely follow-ups:**
- *Job vs all-purpose?* → price, lifecycle, isolation.
- *Why pools?* → faster start.
- *Autoscaling limits?* → slow ramp, shuffle data.

**Signals interviewers look for:** cost-awareness and matching compute to workload.

### 11. Check yourself
- [ ] Choose compute for nightly ETL, ad-hoc analysis and BI dashboards.
- [ ] Write a policy to enforce tags and max size.
- [ ] Explain spot trade-offs.
- [ ] Compare standard and dedicated access modes.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Databricks Pools
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Serverless Generic Compute
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Definition: VPC/VNET
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Job Clusters
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — The Evolution of Data Architectures › Introducing Data Lakes
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Serverless Data Warehouse
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › All-Purpose Clusters
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Attaching a cluster to the Pool
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Traditional Architectures and Modern Data Platforms › Standalone cloud data lake
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Managing Spark Clusters › Understanding cluster types

