---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/06_Detailed_schema_reference_Job_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Job task run timeline table schema

[← Detailed schema reference - Job run timeline table schema](<05_Detailed_schema_reference_Job_run.md>) · [Detailed schema reference - Pipelines table schema →](<07_Detailed_schema_reference_Pipeline.md>) · section 6/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The job task run timeline table is immutable and complete at the time it is produced.

**Table path**: `system.lakeflow.job_task_run_timeline`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this job belongs to |  |
| `workspace_id` | string | The ID of the workspace this job belongs to |  |
| `job_id` | string | The ID of the job | Only unique within a single workspace |
| `run_id` | string | The ID of the task run |  |
| `job_run_id` | string | The ID of the job run |  |
| `parent_run_id` | string | The ID of the parent run |  |
| `period_start_time` | timestamp | The start time for the task or for the time period | Timezone information is recorded at the end of the value with `+00:00` representing UTC. For details on how Databricks slices long runs into hourly intervals, see [timeline slicing logic](#run-timeline-slicing-logic). |
| `period_end_time` | timestamp | The end time for the task or for the time period | Timezone information is recorded at the end of the value with `+00:00` representing UTC. For details on how Databricks slices long runs into hourly intervals, see [timeline slicing logic](#run-timeline-slicing-logic). |
| `task_key` | string | The reference key for a task in a job | This key is only unique within a single job |
| `compute_ids` | array | The compute\_ids array contains IDs of job clusters, interactive clusters, and SQL warehouses used by the job task |  |
| `result_state` | string | The outcome of the job task run | For task runs longer than one hour that are split across multiple rows, this column is populated only in the row that represents the end of the run. For possible values, see [Result state values](#result). |
| `termination_code` | string | The termination code of the task run | For task runs longer than one hour that are split across multiple rows, this column is populated only in the row that represents the end of the run. For possible values, see [Termination code values](#termination). |
| `compute` | array | Details about the compute resources used in the job task run | Not populated for rows emitted before early December 2025 |
| `termination_type` | string | The type of termination for the job task run | Not populated for rows emitted before early December 2025 |
| `task_parameters` | map | The task-level parameters used in the job task run | Contains only the values from [job\_parameters](https://docs.databricks.com/api/workspace/jobs/runnow#job_parameters). Deprecated parameter fields (`notebook_params`, `python_params`, `python_named_params`, `spark_submit_params`, and `sql_params`) are not included. Not populated for rows emitted before early December 2025. |
| `setup_duration_seconds` | long | The duration of the setup phase for the task run in seconds | Not populated for rows emitted before early December 2025 |
| `cleanup_duration_seconds` | long | The duration of the cleanup phase for the task run in seconds | Not populated for rows emitted before early December 2025 |
| `execution_duration_seconds` | long | The duration of the execution phase for the task run in seconds | Not populated for rows emitted before early December 2025 |
