---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dynamic_value_references/02_Supported_value_references"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic value references - Supported value references

[← Use dynamic value references](<01_Use_dynamic_value_references.md>) · [Options for date and time values →](<03_Options_for_date_and_time_values.md>) · section 2/5 of [Dynamic value references](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use dynamic value references in Lakeflow Jobs to pass job run context, such as the job ID, run ID, start time, parameters, and task state, into a job's tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following dynamic value references are supported:

| Reference | Description |
| --- | --- |
| `{{job.id}}` | The unique identifier assigned to the job. |
| `{{job.name}}` | The name of the job at the time of the job run. |
| `{{job.run_id}}` | The unique identifier assigned to the job run. |
| `{{job.repair_count}}` | The number of repair attempts on the current job run. |
| `{{job.start_time.<argument>}}` | A value based on the time (in UTC timezone) that the job run started. The return value is based on the `argument` option. See [Options for date and time values](#time-return-options). |
| `{{job.parameters.<name>}}` | The value of the job-level parameter with the key `<name>`. |
| `{{job.trigger.type}}` | The trigger type of the job run. The possible values are `periodic`, `one_time`, `run_job_task`, `file_arrival`, `continuous`, `table`, and `model`. |
| `{{job.trigger.file_arrival.location}}` | If a [file arrival trigger](<../file_arrival_triggers/_index.md>) is configured for this job, the value of the storage location. |
| `{{job.trigger.table_update.updated_tables}}` | If a [table update trigger](<../trigger_table_update/_index.md>) is configured for this job, a JSON list of tables updated since the last job run in `<catalog>.<schema>.<table>` format. |
| `` {{job.trigger.table_update.`<catalog.schema.table>`.commit_timestamp.iso_datetime}} `` | If a [table update trigger](<../trigger_table_update/_index.md>) is configured for this job, the most recent commit timestamp that triggered the job run. If only one table is monitored, you can omit the table name: `{{job.trigger.table_update.commit_timestamp.iso_datetime}}`. |
| `` {{job.trigger.table_update.`<catalog.schema.table>`.version}} `` | If a [table update trigger](<../trigger_table_update/_index.md>) is configured for this job, the most recent commit version that triggered the job run. If only one table is monitored, you can omit the table name: `{{job.trigger.table_update.version}}`. |
| `{{job.trigger.model.updates}}` | If a [model update trigger](<../model_update_triggers/_index.md>) is configured for this job, a JSON list of the model updates since the last job run. Each entry includes the model name. Depending on the trigger condition, entries might also include the version and alias name. |
| `{{job.trigger.time.<argument>}}` | A value based on the time (in UTC timezone) that the job run was triggered, rounded down to the closest minute for jobs with a cron schedule. The return value is based on the `argument` option. See [Options for date and time values](#time-return-options). |
| `{{task.name}}` | The name of the current task. |
| `{{task.run_id}}` | The unique identifier of the current task run. |
| `{{task.execution_count}}` | The number of times the current task was run (including retries and repairs). |
| `{{task.notebook_path}}` | The notebook path of the current notebook task. |
| `{{tasks.<task_name>.run_id}}` | The unique identifier assigned to the task run for `<task_name>`. |
| `{{tasks.<task_name>.output.catalog_name}}` | The output catalog name for an upstream clean room task. |
| `{{tasks.<task_name>.output.schema_name}}` | The output schema name for an upstream clean room task. This schema stores all output from the clean room task run. |
| `{{tasks.<task_name>.result_state}}` | The result state of task `<task_name>`. The possible values are `success`, `failed`, `excluded`, `canceled`, `evicted`, `timedout`, `upstream_canceled`, `upstream_evicted`, and `upstream_failed`. |
| `{{tasks.<task_name>.error_code}}` | The error code for task `<task_name>` if an error occurred running the task. Examples of possible values are `RunExecutionError`, `ResourceNotFound`, and `UnauthorizedError`. For successful tasks, this evaluates to an empty string. |
| `{{tasks.<task_name>.execution_count}}` | The number of times the task `<task_name>` was run (including retries and repairs). |
| `{{tasks.<task_name>.notebook_path}}` | The path to the notebook for the notebook task `<task_name>`. |
| `{{tasks.<task_name>.values.<value_name>}}` | The task value with the key `<value_name>` that was set by task `<task_name>`. When `<task_name>` ran inside a `For each` task, this resolves to a JSON array of the value that each iteration set, ordered by iteration index. See [Read values from a `For each` task's iterations](<../task_values.md#for-each-outputs>). |
| `{{tasks.<task_name>.output.rows}}` | The output rows of an upstream SQL task `<task_name>`. If passed as the **Inputs** for a `For each` task, each row is sent iteratively to the nested task. SQL output is limited to 1,000 rows, and 48 KB in size. See [SQL output options](#sql-refs). |
| `{{tasks.<task_name>.output.first_row}}` | The first row of the output of an upstream SQL task `<task_name>`. SQL output is limited to 1,000 rows and 48 KB in size. |
| `{{tasks.<task_name>.output.first_row.<column_alias>}}` | The value of the column `<column_alias>` in the first row of the output of an upstream SQL task `<task_name>`. SQL output is limited to 1,000 rows and 48 KB in size. |
| `{{tasks.<task_name>.output.alert_state}}` | The state of an upstream SQL alert task. The value is one of `UNKNOWN`, `OK`, or `TRIGGERED`. |
| `{{tasks.<task_name>.output.response}}` | The final response of an upstream Genie Code task `<task_name>`. Only a successful run with a final message has a response. If the upstream run has none, the task that references it fails. |
| `{{workspace.id}}` | The unique identifier assigned to the workspace. |
| `{{workspace.url}}` | The URL of the workspace. |
| `{{backfill.day}}` | The day part of the start of the time range for the specific backfill job run. See [Backfill jobs](<../backfill_jobs.md>). |
| `{{backfill.is_weekday}}` | Returns `true` if the start of the time range for the specific backfill job run is a weekday. |
| `{{backfill.iso_date}}` | The iso date of the start of the time range for the specific backfill job run. |
| `{{backfill.iso_datetime}}` | The iso datetime of the start of the time range for the specific backfill job run. |
| `{{backfill.iso_weekday}}` | Returns a digit from 1 to 7, representing the day of the week of the start of the time range for the specific backfill job run. |
| `{{backfill.month}}` | The month part of the start of the time range for the specific backfill job run. |
| `{{backfill.timestamp_ms}}` | The timestamp of the start of the time range for the specific backfill job run. |
| `{{backfill.year}}` | The year part of the start of the time range for the specific backfill job run. |

You can set these references with any task. See [Configure task parameters](<../task_parameters.md>). Backfill parameters are only available when creating a [backfill job](<../backfill_jobs.md>).

You can also pass parameters between tasks in a job with *task values*. See [Use task values to pass information between tasks](<../task_values.md>).
