---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Data Engineering Pipelines on Databricks

**L3 Practitioner** · [↑ Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Data engineering pipelines on Databricks combine ingestion (Auto Loader), transformation (batch or streaming), declarative pipelines (DLT), governed objects (Unity Catalog tables and views) and orchestration (Workflows) into a repeatable medallion flow.

### 1. The big picture
A production pipeline needs five things: a way to get data in, a way to transform it, somewhere governed to store it, quality checks, and a scheduler to run it all. Databricks offers a native answer for each, and they interlock around Delta tables. This overview shows how the pieces fit; each child lesson covers one in depth.

### 2. Core concepts and vocabulary
- **Ingestion** — Auto Loader / COPY INTO / connectors into bronze.
- **Transformation** — Spark SQL/DataFrames in batch or Structured Streaming.
- **Declarative pipeline (DLT)** — datasets + expectations managed by the platform.
- **Catalog objects** — tables, views, volumes under catalog.schema.
- **Orchestration** — Workflows jobs, tasks, triggers.
- **Medallion** — bronze/silver/gold layering.
- **Idempotency** — reruns produce the same result.

### 3. How it works, step by step
1. **Land**: source systems drop files or events; Auto Loader or streaming reads ingest incrementally into bronze Delta tables.
2. **Refine**: silver pipelines clean, dedupe, conform — as notebooks/SQL tasks or DLT with expectations.
3. **Serve**: gold tables/materialized views feed BI, ML and sharing.
4. **Govern**: Unity Catalog permissions, lineage, tags per layer.
5. **Orchestrate**: a Workflows job schedules tasks, passes parameters, retries and alerts; code lives in Git and deploys via bundles.
6. **Operate**: monitor runs, expectations, cost; maintain tables (OPTIMIZE/VACUUM).

| Need | Tool | Lesson |
|---|---|---|
| Get files in | Auto Loader / COPY INTO | Ingestion and Auto Loader |
| Transform in batch | Spark SQL/DataFrames | Batch ETL and Transformations |
| Continuous processing | Structured Streaming | Structured Streaming on Databricks |
| Declarative + quality | DLT | Delta Live Tables |
| Store and secure | UC tables/views | Tables, Views and Catalog Objects |
| Schedule and run | Workflows | Workflows and Jobs |

### 4. Worked example
Nightly orders pipeline:
- Auto Loader task ingests `/Volumes/main/landing/orders` into `main.bronze.orders` (`availableNow`).
- A DLT pipeline builds `silver_orders` with expectations and `gold_daily_sales` as a materialized view.
- A Workflows job runs both daily at 02:00 with retries and failure alerts; the definition is in a bundle in Git.
- Analysts query `main.gold.daily_sales` through a SQL warehouse; permissions are granted at the schema level.

### 5. Under the hood
All layers share Delta's transaction log, so downstream tasks always read complete commits, streaming can chain tables, and time travel supports debugging and recovery. State lives in checkpoints (streaming/DLT), the metastore (objects) and the job service (runs). Because compute is ephemeral, nothing important lives on clusters.

### 6. Performance and design implications
- Prefer incremental over full processing at every hop.
- Use job/serverless compute and `availableNow` instead of always-on clusters where freshness allows.
- Compact and cluster tables per layer; tune Spark only where the UI shows the bottleneck.
- Keep logic in modules, orchestration thin.
- Monitor expectations and run durations as first-class metrics.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `cloudFiles` source | incremental ingestion | landing zones |
| `MERGE` / `replaceWhere` | idempotent writes | batch loads |
| `EXPECT` constraints | data quality | DLT |
| Job triggers, retries | reliable scheduling | all production |
| Bundles | CI/CD | team deployments |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| DLT — standard medallion with quality needs | Highly custom control flow |
| Notebook/SQL tasks — full control | Many hand-rolled checks and retries (DLT may be simpler) |
| Streaming — low latency | Daily freshness suffices |

### 9. Common mistakes
- Mixing responsibilities in one huge notebook → hard to test → split by layer.
- Non-idempotent loads → duplicates on retry → MERGE/replaceWhere.
- Unmanaged compute for scheduled work → cost → job clusters.
- No quality gates → bad data propagates → expectations and quarantine.
- No Git/CI → untraceable changes → bundles.

### 10. 🎯 Interview kit
**30-second answer:** Ingest with Auto Loader into bronze, refine in silver and gold using batch, streaming or DLT with expectations, store in Unity Catalog tables, and orchestrate with Workflows — all incremental, idempotent and deployed from Git.

**Structure a longer answer:** layers → tool per layer → governance → orchestration → cost/ops.

**Likely follow-ups:** *DLT vs jobs?* *How handle schema drift?* *How recover from a bad load?*

**Signals interviewers look for:** end-to-end design with idempotency and governance.

### 11. Check yourself
- [ ] Draw the pipeline for a nightly feed with tools per stage.
- [ ] Explain how a failed run is repaired safely.
- [ ] Choose batch vs streaming vs DLT for three cases.
- [ ] List quality gates between layers.
<!-- explainer:end -->

## In this section (study in order)

1. [Ingestion, Auto Loader and COPY INTO](<Ingestion_and_Auto_Loader/_index.md>) (L4 Advanced)
2. [Batch ETL and Transformations](<Batch_ETL_and_Transformations/_index.md>) (L4 Advanced)
3. [Tables, Views and Relational Entities](<Tables_Views_and_Catalog_Objects/_index.md>) (L4 Advanced)
4. [Structured Streaming on Databricks](<Structured_Streaming_on_Databricks/_index.md>) (L4 Advanced)
5. [Delta Live Tables and Lakeflow Pipelines](<Delta_Live_Tables/_index.md>) (L4 Advanced)
6. [Workflows, Jobs and Orchestration](<Workflows_and_Jobs/_index.md>) (L4 Advanced)

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Streaming In and Out of Your Delta Lake › Delta Live Tables
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Discovering Databricks › Summary
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Case Studies › Summary
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Designing and Implementing Automated Data Pipelines in Databricks
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Chapter 2: Batch and Real-Time Processing in Databricks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Chapter 6. Building Production Pipelines
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Traditional Architectures and Modern Data Platforms › Standalone cloud data lake
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Discovering Databricks › Databricks jobs
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Running the Job › Conclusion
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Chapter 9. Certification Overview › Key Topics Covered

