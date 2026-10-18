---
id: "TOOLS/Databricks/01_Platform_and_Compute/Platform_Architecture"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Databricks Platform Architecture

**L4 Advanced** · [↑ Databricks Platform, Workspace and Compute](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Databricks splits into a vendor-run control plane (UI, jobs, notebooks, metadata) and a customer-account data plane (clusters, storage) so your data and compute stay in your cloud while the platform is managed for you.

### 1. The big picture
Databricks is a managed lakehouse platform built around Apache Spark and Delta Lake. Instead of running Hadoop-style clusters yourself, you get workspaces where notebooks, jobs, SQL and ML run on elastic compute that reads open-format data in your own cloud storage. Understanding which parts run where explains security, networking, cost and troubleshooting.

### 2. Core concepts and vocabulary
- **Control plane** — Databricks-managed services: web app, REST API, notebook storage, job scheduler, cluster manager, metadata.
- **Data plane** — where processing happens: clusters (VMs) in *your* cloud account (classic) or in Databricks' account (serverless).
- **Workspace** — an environment (URL) holding notebooks, clusters, jobs, users; tied to one cloud region.
- **Account** — top level that owns many workspaces, users, metastore and billing.
- **Unity Catalog metastore** — governance layer for catalogs, schemas, tables, permissions across workspaces.
- **DBFS** — Databricks File System, an abstraction over cloud object storage.
- **Databricks Runtime (DBR)** — the cluster image: Spark, Delta, libraries (ML, GPU variants, Photon).
- **Photon** — vectorised C++ query engine accelerating SQL/DataFrame work.
- **Serverless compute** — Databricks-managed compute with instant start, no cluster management.

### 3. How it works, step by step
1. A user signs in to the workspace (control plane) via SSO.
2. They write a notebook or define a job; code and metadata are stored in the control plane.
3. When run, the cluster manager requests VMs in the data plane (your VPC/VNet), starts the driver and workers with a DBR image.
4. The driver pulls the code from the control plane over a secure channel and Spark executes tasks on workers.
5. Workers read and write data in cloud object storage (S3 / ADLS / GCS), often Delta tables registered in Unity Catalog.
6. Results return to the notebook; logs and metrics are viewable in the UI; clusters auto-terminate when idle.

| Component | Lives in | Examples |
|---|---|---|
| Control plane | Databricks account | UI, jobs service, notebooks, cluster manager |
| Classic data plane | Your cloud account | cluster VMs, storage, network |
| Serverless data plane | Databricks account | serverless SQL/jobs/notebooks |
| Storage | Your cloud account | Delta tables, DBFS root, volumes |

### 4. Worked example
```python
# Notebook cell executing in the data plane
df = spark.read.table("main.sales.orders")      # Unity Catalog three-level name
display(df.groupBy("region").sum("amount"))
```
```sql
SELECT current_metastore(), current_catalog(), current_schema();
```
Reading it: the notebook text lives in the control plane; the `spark.read` executes on cluster workers which fetch Parquet files from your storage account using credentials governed by Unity Catalog. Only results sent to the UI traverse back to the control plane.

### 5. Under the hood
Classic compute uses a secure-cluster-connectivity (no public IP) design: workers open outbound tunnels to the control plane, so no inbound ports are required. Cloud-specific details: AWS uses cross-account IAM roles, Azure uses a managed resource group and VNet injection option, GCP uses service accounts. Cluster resources (VMs, disks) are created by the control plane with permissions you delegate, and tagged so costs can be traced. Unity Catalog adds a separate governance path: temporary scoped credentials are vended to compute for each table access.

### 6. Performance and design implications
- Keep workspace, storage and metastore in the same region to avoid egress and latency.
- Serverless trades control for fast start and lower admin; classic gives network and instance control.
- Photon-enabled runtimes speed SQL/ETL at a higher DBU rate — benchmark.
- Costs have two parts: Databricks units (DBUs) plus cloud VM/storage charges (classic).
- Use multiple workspaces for environment/team isolation, sharing one metastore.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Workspace URL / account console | manage workspaces, users | admin |
| Runtime version selector | choose DBR/Photon/ML/GPU | cluster creation |
| VNet/VPC injection, secure cluster connectivity | network isolation | regulated environments |
| `current_metastore()` | which metastore is attached | debugging governance |
| Cluster tags | cost attribution | chargeback |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Classic compute — custom networking, specific instances | You want zero cluster administration |
| Serverless — spiky workloads, quick start | Strict network or custom library/OS needs |
| Many workspaces, one metastore — isolation + shared governance | Governance is per-workspace legacy Hive metastores |

### 9. Common mistakes
- Assuming data is stored in Databricks → it is in your cloud storage → manage storage lifecycle yourself.
- Cross-region workspace and storage → latency and egress → colocate.
- Ignoring tags → cost surprises → enforce cluster policies with tags.
- Treating DBFS root as production storage → no governance → use Unity Catalog locations/volumes.
- One giant workspace for all teams → permission sprawl → split by environment.

### 10. 🎯 Interview kit
**30-second answer:** Databricks has a control plane run by the vendor (UI, jobs, notebooks) and a data plane where clusters run in your cloud account (or serverless in Databricks'). Data stays in your object storage; Unity Catalog governs access.

**Structure a longer answer:** clarify (cloud, security needs) → planes and what runs where → data flow of a job → trade-offs (classic vs serverless) → cost and governance.

**Likely follow-ups:**
- *Where does my data live?* → your storage.
- *How do clusters reach the control plane?* → outbound secure tunnel.
- *Workspace vs account?* → account owns workspaces/metastore.

**Signals interviewers look for:** accurate plane separation, awareness of networking and cost.

### 11. Check yourself
- [ ] Draw control vs data plane and place five components.
- [ ] Trace a notebook query from click to storage read.
- [ ] Explain classic vs serverless trade-offs.
- [ ] Name two ways cost shows up.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Deployment of Databricks Resources
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › High-Level Architecture of the Databricks Lakehouse
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Third-party platform implementation
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Databricks Platform Architecture
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — E › G
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Mounting Azure Data Lake in Databricks
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 1: Fundamentals of Data Engineering › Overview of Databricks Architecture and Components
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data Catalogs › Using Databricks
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — D
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Deploying Databricks on Microsoft Azure

