---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines/Workflows_and_Jobs"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Workflows, Jobs and Orchestration

**L4 Advanced** · [↑ Data Engineering Pipelines on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Databricks Workflows (Jobs) orchestrate multi-task pipelines — notebooks, SQL, Python, DLT pipelines, dbt — with dependencies, schedules or triggers, retries, parameters and alerts.

### 1. The big picture
Code alone doesn't make a pipeline; something must run it on time, in order, with retries and notifications. Workflows is the native orchestrator: a **job** is a DAG of **tasks**, each running on job compute or serverless. For cross-system orchestration teams may still use Airflow, but for lakehouse-native pipelines Workflows is simplest and best integrated with Unity Catalog, lineage and billing.

### 2. Core concepts and vocabulary
- **Job** — named workflow with tasks, schedule, permissions.
- **Task** — unit of work: notebook, Python script/wheel, SQL, DLT pipeline, dbt, JAR, `Run Job`.
- **Dependencies** — task graph; `depends_on` with outcome conditions.
- **Job cluster** — compute created for the run, shareable across tasks.
- **Trigger** — schedule (cron), file arrival, table update, continuous, or manual/API.
- **Parameters** — job and task parameters passed into code.
- **Task values** — small outputs passed between tasks (`dbutils.jobs.taskValues`).
- **If/else and For-each tasks** — control flow.
- **Retries / timeouts / max concurrent runs** — resilience controls.
- **Repair run** — rerun only failed tasks and their dependents.
- **Notifications** — email, Slack, webhooks on start/success/failure/duration.
- **Asset Bundles (DABs)** — YAML definition of jobs for CI/CD.

### 3. How it works, step by step
1. Define tasks and dependencies (ingest → transform → publish).
2. Assign compute: a shared job cluster, serverless, or existing cluster.
3. Set parameters (`run_date`), retries, timeouts, and alerts.
4. Choose the trigger: cron expression with timezone, file arrival on a volume, or upstream table update.
5. The scheduler starts a run; tasks execute when dependencies succeed; failed tasks retry per policy.
6. On failure, use *repair run* to rerun just failed parts after fixing the cause.
7. Review run history, task output, Spark UI and costs in the UI or system tables.
8. Version the definition in Git and deploy with bundles.

### 4. Worked example
```yaml
# databricks.yml (Asset Bundle excerpt)
resources:
  jobs:
    nightly_sales:
      name: nightly_sales
      schedule: {quartz_cron_expression: "0 0 2 * * ?", timezone_id: "UTC"}
      parameters: [{name: run_date, default: "{{job.start_time.iso_date}}"}]
      email_notifications: {on_failure: ["data-eng@corp.com"]}
      job_clusters:
        - job_cluster_key: etl
          new_cluster: {spark_version: "15.4.x-scala2.12", node_type_id: "Standard_E8ds_v5",
                        autoscale: {min_workers: 2, max_workers: 8}}
      tasks:
        - task_key: bronze
          notebook_task: {notebook_path: ../src/bronze, base_parameters: {run_date: "{{job.parameters.run_date}}"}}
          job_cluster_key: etl
          max_retries: 2
        - task_key: silver
          depends_on: [{task_key: bronze}]
          notebook_task: {notebook_path: ../src/silver}
          job_cluster_key: etl
        - task_key: gold_dlt
          depends_on: [{task_key: silver}]
          pipeline_task: {pipeline_id: ${resources.pipelines.gold.id}}
```
Reading it: three tasks run at 02:00 UTC, bronze retries twice, one shared job cluster serves the notebooks, failures email the team. If `silver` fails, a repair run executes `silver` and `gold_dlt` only.

### 5. Under the hood
The job service (control plane) schedules runs and instructs the cluster manager to start compute. Tasks sharing a job cluster run on the same cluster, saving startup time but sharing resources. Task values pass small JSON between tasks; large data must go through tables. Runs are recorded with metadata that feeds `system.lakeflow` tables for auditing and cost. Triggers like table update or file arrival poll metadata at intervals, avoiding always-on compute.

### 6. Performance and design implications
- Use job clusters/serverless, not all-purpose, for cost and isolation.
- Share a cluster across tasks that run sequentially; split clusters for parallel heavy tasks.
- Make each task idempotent so retries and repairs are safe.
- Set timeouts and duration alerts to catch hung jobs.
- Limit concurrent runs to avoid overlapping loads of the same partition.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Task dependencies / run-if conditions | ordering and control | pipelines |
| `max_retries`, `timeout_seconds` | resilience | flaky sources |
| Cron / file-arrival / table-update trigger | start condition | scheduling |
| Parameters + task values | pass data | parameterised runs |
| Repair run | partial rerun | after failure |
| `databricks bundle deploy` | CI/CD | production |
| Max concurrent runs | prevent overlap | incremental loads |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Workflows — lakehouse-native pipelines | Orchestrating many external systems (Airflow/ADF) |
| Shared job cluster — sequential tasks | Parallel heavy tasks needing independent sizing |
| File-arrival trigger — event-driven loads | Strict time-of-day cutoffs (use cron) |

### 9. Common mistakes
- Non-idempotent tasks with retries → duplicates → MERGE/replaceWhere.
- Jobs defined by clicking only → drift → bundles in Git.
- Passing big data via task values → size limits → write tables.
- Overlapping runs of the same job → clobbered data → max concurrent = 1.
- No failure alerts → silent breakage → notifications.

### 10. 🎯 Interview kit
**30-second answer:** A Workflows job is a DAG of tasks (notebooks, SQL, DLT, dbt) with a trigger, job compute, retries, parameters and alerts. Use repair runs to rerun failures and bundles to deploy from Git.

**Structure a longer answer:** tasks/DAG → compute → trigger → resilience → monitoring → CI/CD.

**Likely follow-ups:** *Retry vs repair?* *Pass data between tasks?* *Workflows vs Airflow?*

**Signals interviewers look for:** idempotency and operability.

### 11. Check yourself
- [ ] Build a three-task job with dependencies and alerts.
- [ ] Explain repair run semantics.
- [ ] Pick a trigger type for three scenarios.
- [ ] Say why tasks must be idempotent.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Orchestrating Workflows
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Scheduling and Orchestrating Data Pipelines Using Databricks Jobs
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Best Practices for Handling Complex Workflows and Task Dependencies
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Introduction to Databricks Jobs and Notebooks for Workflow Automation
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Utilizing Databricks Monitoring and Debugging Tools for Workflow Optimization
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Running the Job
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Techniques for Managing Dependencies in Databricks Workflows
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Managing Dependencies and Scheduling Data Pipelines
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Orchestrating Workflows › Creating Databricks Jobs
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Running the Job › Debugging Jobs

