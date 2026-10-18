---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/04_Detailed_schema_reference_Job_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Job task table schema

[← Detailed schema reference - Jobs table schema](<03_Detailed_schema_reference_Jobs_tab.md>) · [Detailed schema reference - Job run timeline table schema →](<05_Detailed_schema_reference_Job_run.md>) · section 4/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `job_tasks` table is a slowly changing dimension table (SCD2). When a row changes, a new row is emitted with the updated values, so the table contains the full history of each job task. See [Query an SCD2 table](#scd2).

**Table path**: `system.lakeflow.job_tasks`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this job belongs to |  |
| `workspace_id` | string | The ID of the workspace this job belongs to |  |
| `job_id` | string | The ID of the job | Only unique within a single workspace |
| `task_key` | string | The reference key for a task in a job | Only unique within a single job |
| `depends_on_keys` | array | The task keys of all upstream dependencies of this task |  |
| `change_time` | timestamp | The time when the task was last modified | Timezone recorded as +00:00 (UTC). Saving a job without changing its settings doesn't emit new rows for its tasks. |
| `delete_time` | timestamp | The time when a task was deleted by the user | Timezone recorded as +00:00 (UTC) |
| `timeout_seconds` | long | The timeout duration for the task in seconds | Not populated for rows emitted before early December 2025 |
| `health_rules` | array | Set of health rules defined for this job task | Not populated for rows emitted before early December 2025 |

#### Example query

```sql
-- Get the most recent version of each job task
SELECT
  *,
  ROW_NUMBER() OVER(PARTITION BY workspace_id, job_id, task_key ORDER BY change_time DESC) as rn
FROM
  system.lakeflow.job_tasks QUALIFY rn=1
```
