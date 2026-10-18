---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/05_Detailed_schema_reference_Job_run"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Job run timeline table schema

[← Detailed schema reference - Job task table schema](<04_Detailed_schema_reference_Job_task.md>) · [Detailed schema reference - Job task run timeline table schema →](<06_Detailed_schema_reference_Job_task.md>) · section 5/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The job run timeline table is immutable and complete at the time it is produced.

**Table path**: `system.lakeflow.job_run_timeline`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this job belongs to |  |
| `workspace_id` | string | The ID of the workspace this job belongs to |  |
| `job_id` | string | The ID of the job | This key is only unique within a single workspace |
| `run_id` | string | The ID of the job run |  |
| `period_start_time` | timestamp | The start time for the run or for the time period | Timezone information is recorded at the end of the value with `+00:00` representing UTC. For details on how Databricks slices long runs into hourly intervals, see [timeline slicing logic](#run-timeline-slicing-logic). |
| `period_end_time` | timestamp | The end time for the run or for the time period | Timezone information is recorded at the end of the value with `+00:00` representing UTC. For details on how Databricks slices long runs into hourly intervals, see [timeline slicing logic](#run-timeline-slicing-logic). |
| `trigger_type` | string | The type of trigger that can fire a run | For possible values, see [Trigger type values](#trigger) |
| `run_type` | string | The type of job run | For possible values, see [Run type values](#run-type) |
| `run_name` | string | The user-supplied run name associated with this job run |  |
| `compute_ids` | array | Array containing the job compute IDs for the parent job run | Use for identifying the job cluster used by `WORKFLOW_RUN` run types. For other compute information, refer to the `job_task_run_timeline` table. |
| `result_state` | string | The outcome of the job run | For runs longer than one hour that are split across multiple rows, this column is populated only in the row that represents the end of the run. For possible values, see [Result state values](#result). |
| `termination_code` | string | The termination code of the job run | For runs longer than one hour that are split across multiple rows, this column is populated only in the row that represents the end of the run. For possible values, see [Termination code values](#termination). |
| `job_parameters` | map | The job-level parameters used in the job run | Contains only the values from [job\_parameters](https://docs.databricks.com/api/workspace/jobs/runnow#job_parameters). Deprecated parameter fields (`notebook_params`, `python_params`, `python_named_params`, `spark_submit_params`, and `sql_params`) are not included. |
| `source_task_run_id` | string | The ID of the source task run. Use this column to identify which task run triggered this job run. | Not populated for rows emitted before early December 2025 |
| `root_task_run_id` | string | The ID of the root task run. Use this column to identify which task run triggered this job run. | Not populated for rows emitted before early December 2025 |
| `compute` | array | Details about the compute resources used in the job run | Not populated for rows emitted before early December 2025 |
| `termination_type` | string | The type of termination for the job run | Not populated for rows emitted before early December 2025 |
| `setup_duration_seconds` | long | The duration of the setup phase for the job run in seconds | Not populated for rows emitted before early December 2025 |
| `queue_duration_seconds` | long | The duration spent in the queue for the job run in seconds | Not populated for rows emitted before early December 2025 |
| `run_duration_seconds` | long | The total duration of the job run in seconds | Not populated for rows emitted before early December 2025 |
| `cleanup_duration_seconds` | long | The duration of the cleanup phase for the job run in seconds | Not populated for rows emitted before early December 2025 |
| `execution_duration_seconds` | long | The duration of the execution phase for the job run in seconds | Not populated for rows emitted before early December 2025 |

Note

The duration columns in the `job_run_timeline` table (`setup_duration_seconds`, `queue_duration_seconds`, `run_duration_seconds`, `cleanup_duration_seconds`, and `execution_duration_seconds`) are only populated for single-task jobs that were created using the legacy Jobs APIs (for example, `/api/2.0/jobs/create`). For non-legacy or multi-task job runs, these columns log a value of `0`.

For all non-legacy or multi-task job runs, use the [`job_task_run_timeline`](#task-timeline) table, which reports durations per task run.

#### Example query

```sql
-- This query gets the daily job count for a workspace for the last 7 days:
SELECT
  workspace_id,
  COUNT(DISTINCT run_id) as job_count,
  to_date(period_start_time) as date
FROM system.lakeflow.job_run_timeline
WHERE
  period_start_time > CURRENT_TIMESTAMP() - INTERVAL 7 DAYS
GROUP BY ALL

-- This query returns the daily job count for a workspace for the last 7 days, distributed by the outcome of the job run.
SELECT
  workspace_id,
  COUNT(DISTINCT run_id) as job_count,
  result_state,
  to_date(period_start_time) as date
FROM system.lakeflow.job_run_timeline
WHERE
  period_start_time > CURRENT_TIMESTAMP() - INTERVAL 7 DAYS
  AND result_state IS NOT NULL
GROUP BY ALL

-- This query returns the average time of job runs, measured in seconds. The records are organized by job. A top 90 and a 95 percentile column show the average lengths of the job's longest runs.
with job_run_duration as (
    SELECT
        workspace_id,
        job_id,
        run_id,
        CAST(SUM(period_end_time - period_start_time) AS LONG) as duration
    FROM
        system.lakeflow.job_run_timeline
    WHERE
      period_start_time > CURRENT_TIMESTAMP() - INTERVAL 7 DAYS
    GROUP BY ALL
)
SELECT
    t1.workspace_id,
    t1.job_id,
    COUNT(DISTINCT t1.run_id) as runs,
    MEAN(t1.duration) as mean_seconds,
    AVG(t1.duration) as avg_seconds,
    PERCENTILE(t1.duration, 0.9) as p90_seconds,
    PERCENTILE(t1.duration, 0.95) as p95_seconds
FROM
    job_run_duration t1
GROUP BY ALL
ORDER BY mean_seconds DESC
LIMIT 100

-- This query provides a historical runtime for a specific job based on the `run_name` parameter. For the query to work, you must set the `run_name`.
SELECT
  workspace_id,
  run_id,
  SUM(period_end_time - period_start_time) as run_time
FROM system.lakeflow.job_run_timeline
WHERE
  run_type="SUBMIT_RUN"
  AND run_name = :run_name
  AND period_start_time > CURRENT_TIMESTAMP() - INTERVAL 60 DAYS
GROUP BY ALL

-- This query collects a list of retried job runs with the number of retries for each run.
with repaired_runs as (
    SELECT
    workspace_id, job_id, run_id, COUNT(*) - 1 as retries_count
    FROM system.lakeflow.job_run_timeline
    WHERE result_state IS NOT NULL
    GROUP BY ALL
    HAVING retries_count > 0
    )
SELECT
    *
FROM repaired_runs
ORDER BY retries_count DESC
    LIMIT 10;
```
