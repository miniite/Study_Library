---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/11_Reference_values"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Reference values

[← Troubleshooting](<10_Troubleshooting.md>) · [overview ↑](<_index.md>) · section 11/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following section includes references for select columns in jobs-related tables.

### Slicing logic in the timeline tables

The `period_start_time` and `period_end_time` columns in the `job_run_timeline` and `job_task_run_timeline` tables record the active period of a job run or task run.

Warning

Starting on January 19, 2026, new rows emitted to the timeline tables will use a [clock-hour-aligned slicing logic](#clock-hour-slicing-logic). Existing rows will remain unchanged.

Slices are created at one-hour intervals based on the run's start time. For example, a job starting at 4:47 PM creates slices from 4:47-5:47 PM, 5:47-6:47 PM, and so on.

Slices will align to clock hour boundaries. For example, a job starting at 4:47 PM will create slices from 4:47-5:00 PM, 5:00-6:00 PM, 6:00-7:00 PM, and so on. See [clock-hour-aligned slicing logic](#clock-hour-slicing-logic) for details.

Each row records up to an hour of runtime. Runs that last longer than 1 hour are recorded over multiple rows. This slicing ensures hourly granularity for monitoring long-running jobs.

Note

If a run never began execution, it is represented by a row where `period_start_time` equals `period_end_time`. This indicates no active runtime. To understand why the run didn't start, check the `termination_code` column.

#### Short-running jobs

For runs shorter than 1 hour, a single row is emitted, with `period_start_time` set to the run’s start time and `period_end_time` set to the run’s end time.

For example, a job started at 12:13 PM UTC and ended at 12:45 PM UTC is represented by a single row:

| workspace\_id | job\_id | run\_id | period\_start\_time | period\_end\_time |
| --- | --- | --- | --- | --- |
| 6051921418418893 | 280090038844882 | 174832649710507 | 2025-06-08T12:13:01.605 | 2025-06-08T12:45:06.009 |

#### Long-running jobs

For runs that last longer than 1 hour, multiple rows are emitted with the same `run_id`, each representing up to one hour of the run's duration:

- The first row starts at the run's actual start time and ends at the end of the first run hour.
- Intermediate rows (if any) span full hourly windows, aligned to the previous slice `period_end_time`.
- The last row starts at the beginning of the previous slice and ends at the run's actual end time.

For example, a job that ran from 4:47 PM UTC to 8:28 PM UTC is sliced into multiple rows. Each row represents an hour of activity, except for the last row, which may be shorter:

| workspace\_id | job\_id | run\_id | period\_start\_time | period\_end\_time |
| --- | --- | --- | --- | --- |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-07-01T16:47:55.992 | 2025-07-01T17:47:56.434 |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-07-01T17:47:56.434 | 2025-07-01T18:47:58.876 |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-07-01T18:47:58.876 | 2025-07-01T19:47:59.682 |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-07-01T19:47:59.682 | 2025-07-01T20:28:29.743 |

#### Clock-hour-aligned slicing logic

Note

This slicing logic applies to new rows in the jobs timeline tables starting **January 19, 2026**.

Starting January 19, 2026, the timeline tables use clock-hour-aligned slicing. All time slices align to standard clock hour boundaries.

For job runs shorter than 1 hour that start and end within the same clock hour, a single row is emitted:

| workspace\_id | job\_id | run\_id | period\_start\_time | period\_end\_time |
| --- | --- | --- | --- | --- |
| 6051921418418893 | 280090038844882 | 174832649710507 | 2025-12-08T12:13:01.605 | 2025-12-08T12:45:06.009 |

For job runs that cross clock-hour boundaries, multiple rows are emitted with slices aligned to clock hours:

- The first row starts at the run's actual start time and ends at the next clock hour boundary.
- Intermediate rows (if any) span complete clock hours. For example: 2:00-3:00 PM and 3:00-4:00 PM.
- The last row starts at a clock hour boundary and ends at the run's actual end time.

For example, a job run that ran from 1:25 AM UTC to 3:40 AM UTC is sliced into three rows:

| workspace\_id | job\_id | run\_id | period\_start\_time | period\_end\_time |
| --- | --- | --- | --- | --- |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-12-01T01:25:00.000 | 2025-12-01T02:00:00.000 |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-12-01T02:00:00.000 | 2025-12-01T03:00:00.000 |
| 6051921418418893 | 280090038844882 | 55408597258956 | 2025-12-01T03:00:00.000 | 2025-12-01T03:40:00.000 |

### Trigger type values

For more information on the types of job triggers, see [Automate jobs with schedules and triggers](<../../07_Data_Engineering/triggers.md>).

In the `job_run_timeline` and `jobs` tables, the possible values for the `trigger_type` column are:

| Trigger type | Description | Applicable tables |
| --- | --- | --- |
| `CONTINUOUS` | The job or run is triggered by a continuous trigger that keeps the job running. | `job_run_timeline`, `jobs` |
| `CRON` | The job or run is triggered on a recurring schedule using cron syntax. | `job_run_timeline`, `jobs` |
| `FILE_ARRIVAL` | The job or run is triggered when new files arrive in a configured storage location. | `job_run_timeline`, `jobs` |
| `MODEL` | The job or run is triggered by a model version serving event. | `job_run_timeline`, `jobs` |
| `MULTIPLE` | The job has two or more triggers. The `trigger` column is `NULL`. Read the `triggers` array instead. | `jobs` |
| `ONETIME` | The job run was triggered by a one-time manual or API trigger. | `job_run_timeline` |
| `ONETIME_RETRY` | The job or run was triggered as a retry of a previous failed run. | `job_run_timeline`, `jobs` |
| `PERIODIC` | The job or run is triggered by a periodic schedule based on a time interval (for example, every hour). | `job_run_timeline`, `jobs` |
| `RUN_JOB_TASK` | The job run was triggered as part of a run job task from another job. | `job_run_timeline` |
| `TABLE` | The job or run is triggered by a table update using a table trigger configuration. | `job_run_timeline`, `jobs` |
| `NULL` | The trigger type is not set. This can occur for older job records or jobs where the trigger type was not configured. | `jobs` |

### Run type values

In the `job_run_timeline` table, the possible values for the `run_type` column are:

| Type | Description | UI Location | API Endpoint | System Tables |
| --- | --- | --- | --- | --- |
| `JOB_RUN` | Standard job execution | Jobs & Job Runs UI | /jobs and /jobs/runs endpoints | jobs, job\_tasks, job\_run\_timeline, job\_task\_run\_timeline |
| `SUBMIT_RUN` | One-time run via [POST /jobs/runs/submit](https://docs.databricks.com/api/workspace/jobs/submit) | Job Runs UI only | /jobs/runs endpoints only | job\_run\_timeline, job\_task\_run\_timeline |
| `WORKFLOW_RUN` | Run initiated from [notebook workflow](<../../20_Notebooks/notebook_workflows/_index.md>) | Not visible | Not accessible | job\_run\_timeline |

### Result state values

In the `job_task_run_timeline` and `job_run_timeline` tables, the possible values for the `result_state` column are:

| State | Description |
| --- | --- |
| `SUCCEEDED` | The run completed successfully. |
| `FAILED` | The run completed with an error. |
| `SKIPPED` | Run was never executed because a condition was not met. |
| `CANCELLED` | The run was canceled at the user's request. |
| `TIMED_OUT` | The run was stopped after reaching the timeout. |
| `ERROR` | The run completed with an error. |
| `BLOCKED` | The run was blocked on an upstream dependency. |
| `NULL` | The row represents an intermediate slice of a long-running job. The `result_state` is only available in the row that represents the end of the run. |

### Termination code values

In the `job_task_run_timeline` and `job_run_timeline` tables, the possible values for the `termination_code` column are:

| Termination code | Description |
| --- | --- |
| `SUCCESS` | The run was completed successfully. |
| `CANCELLED` | The run was canceled during execution by the Databricks platform; for example, if the maximum run duration was exceeded. |
| `SKIPPED` | Run was never executed, for example, if the upstream task run failed, the dependency type condition was not met, or there were no material tasks to execute. |
| `DRIVER_ERROR` | The run encountered an error while communicating with the Spark Driver. |
| `CLUSTER_ERROR` | The run failed due to a cluster error. |
| `REPOSITORY_CHECKOUT_FAILED` | Failed to complete the checkout due to an error when communicating with the third party service. |
| `INVALID_CLUSTER_REQUEST` | The run failed because it issued an invalid request to start the cluster. |
| `WORKSPACE_RUN_LIMIT_EXCEEDED` | The workspace has reached the quota for the maximum number of concurrent active runs. Consider scheduling the runs over a larger time frame. |
| `FEATURE_DISABLED` | The run failed because it tried to access a feature unavailable for the workspace. |
| `CLUSTER_REQUEST_LIMIT_EXCEEDED` | The number of cluster creation, start, and upsize requests has exceeded the allotted rate limit. Consider spreading the run execution over a larger time frame. |
| `STORAGE_ACCESS_ERROR` | The run failed due to an error when accessing the customer blob storage. |
| `RUN_EXECUTION_ERROR` | The run was completed with task failures. |
| `UNAUTHORIZED_ERROR` | The run failed due to a permission issue while accessing a resource. |
| `LIBRARY_INSTALLATION_ERROR` | The run failed while installing the user-requested library. The causes might include, but are not limited to: the provided library is invalid, or insufficient permissions to install the library. |
| `MAX_CONCURRENT_RUNS_EXCEEDED` | The scheduled run exceeds the limit of maximum concurrent runs set for the job. |
| `MAX_SPARK_CONTEXTS_EXCEEDED` | The run is scheduled on a cluster that has already reached the maximum number of contexts it is configured to create. |
| `RESOURCE_NOT_FOUND` | A resource necessary for running the execution does not exist. |
| `INVALID_RUN_CONFIGURATION` | The run failed due to an invalid configuration. |
| `CLOUD_FAILURE` | The run failed due to a cloud provider issue. |
| `MAX_JOB_QUEUE_SIZE_EXCEEDED` | The run was skipped due to reaching the job-level queue size limit. |

### Pipeline type values

In the `pipelines` table, the possible values for the `pipeline_type` column are:

| Pipeline type | Description |
| --- | --- |
| `ETL_PIPELINE` | Standard pipeline |
| `MATERIALIZED_VIEW` | [Materialized views in Databricks SQL](<../../09_Data_warehousing/materialized/_index.md>) |
| `STREAMING_TABLE` | [Streaming tables in Databricks SQL](<../../09_Data_warehousing/streaming/_index.md>) |
| `INGESTION_PIPELINE` | [Lakeflow Connect ingestor](https://learn.microsoft.com/en-us/azure/databricks/ingestion/overview) |
| `INGESTION_GATEWAY` | [Lakeflow Connect gateway ingestor](https://learn.microsoft.com/en-us/azure/databricks/ingestion/overview) |

### Pipeline result reference

In the `pipeline_update_timeline` table, the possible values for the `result_state` column are:

- `COMPLETED`
- `FAILED`
- `CANCELED`

### Pipeline settings reference

In the `pipelines` table, the possible values for the `settings` column are:

| Value | Description |
| --- | --- |
| `photon` | A flag indicating whether to use [Photon](<../../18_Compute/photon.md>) to run the pipeline |
| `development` | A flag indicating whether to run the pipeline in development or production mode |
| `continuous` | A flag indicating whether to run the pipeline continuously |
| `serverless` | A flag indicating whether to run the pipeline on a serverless cluster |
| `edition` | The product edition to run the pipeline |
| `channel` | The version of the pipeline runtime to use |

### Pipeline update type values

In the `pipeline_update_timeline` table, the possible values for the `update_type` column are:

- `FULL_REFRESH`
- `REFRESH`
- `VALIDATE`

### Pipeline trigger type values

In the `pipeline_update_timeline` table, the possible values for the `trigger_type` column are:

- `API_CALL`
- `RETRY_ON_FAILURE`
- `SERVICE_UPGRADE`
- `SCHEMA_CHANGE`
- `JOB_TASK`
- `USER_ACTION`
- `DBSQL_REQUEST`
- `SETTINGS_CHANGE`
- `SCHEMA_EXPLORATION`
- `INFRASTRUCTURE_MAINTENANCE`
- `START_RESOURCES`
- `DEBUG_INGESTION`
- `NOTEBOOK_TASK`
- `DATABRICKS_CONNECT_QUERY`
- `PREDICTED_EXHAUSTION_RESTART`

### Pipeline trigger type details

When the pipeline trigger type is `JOB_TASK`, then the `trigger_details` column is filled in with the following values:

| Value | Description | Notes |
| --- | --- | --- |
| `job_task.job_id` | The ID of the job that triggered the pipeline update |  |
| `job_task.job_task_run_id` | The ID of the job task run that triggered the pipeline update |  |
| `job_task.performance_target` | The performance target used for the pipeline update | Populated only for serverless pipeline updates. Either `PERFORMANCE_OPTIMIZED` or `STANDARD`. |
