---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/16_Workspace_level_events_Job_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Job events

[← Workspace-level events - Instance pool events](<15_Workspace_level_events_Instance_po.md>) · [Workspace-level events - Lakeflow pipelines events →](<17_Workspace_level_events_Lakeflow_pi.md>) · section 16/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [jobs](<../../07_Data_Engineering/jobs.md>).

These events are logged under the `service_name` of `jobs`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `cancel` | A job run is cancelled. | - `run_id` |
| `cancelAllRuns` | A user cancels all runs on a job. | - `all_queued_runs` - `job_id` |
| `changeJobAcl` | A user updates permissions on a job. | - `shardName` - `aclPermissionSet` - `resourceId` - `targetUserId` |
| `create` | A user creates a job. | - `budget_policy_id` - `compute` - `continuous` - `create_as_untouched` - `deployment` - `description` - `edit_mode` - `email_notifications` - `environments` - `existing_cluster_id` - `git_source` - `health` - `idempotency_token` - `job_clusters` - `job_type` - `libraries` - `max_concurrent_runs` - `max_retries` - `min_retry_interval_millis` - `name` - `new_cluster` - `notebook_task` - `notification_settings` - `parameters` - `performance_target` - `queue` - `retry_on_timeout` - `run_as` - `run_as_user_name` - `schedule` - `spark_jar_task` - `spark_python_task` - `spark_submit_task` - `tags` - `tasks` - `timeout_seconds` - `trigger` - `webhook_notifications` |
| `delete` | A user deletes a job. | - `job_id` |
| `deleteRun` | A user deletes a job run. | - `run_id` - `job_id` |
| `deleteTaskValues` | A user deletes task values for a job run. | - `ids` |
| `getRunOutput` | A user makes an API call to get a run output. | - `run_id` - `is_from_webapp` - `notebook_output_limit` - `skip_additional_acl_checks` |
| `repairRun` | A user repairs a job run. | - `run_id` - `latest_repair_id` - `rerun_tasks` - `rerun_all_failed_tasks` - `rerun_dependent_tasks` - `job_parameters` |
| `reset` | A job is reset. | - `job_id` - `new_settings` |
| `resetJobAcl` | A user requests the change of a job's permissions. | - `grants` - `job_id` |
| `runCommand` | Available when verbose audit logs are enabled. Emitted after a command in a notebook is executed by a job run. A command corresponds to a cell in a notebook. | - `jobId` - `runId` - `notebookId` - `executionTime` - `status` - `commandId` - `commandText` - `clusterId` - `commandLanguage` |
| `runFailed` | A job run fails or is canceled. | - `jobClusterType` - `jobTriggerType` - `jobId` - `jobTaskType` - `runId` - `jobTerminalState` - `idInJob` - `orgId` - `runCreatorUserName` - `clusterId` - `jobRunId` - `multitaskParentRunId` - `parentRunId` - `repairId` - `taskDependencies` - `taskDependencyType` - `taskKey` |
| `runNow` | A user triggers an on-demand job run. | - `notebook_params` - `job_id` - `jar_params` - `workflow_context` - `job_parameters` - `idempotency_token` - `only` - `performance_target` - `pipeline_params` - `python_params` - `queue` |
| `runStart` | Emitted when a job run starts after validation and cluster creation. The request parameters emitted from this event depend on the type of tasks in the job. In addition to the parameters listed, they can include:   - `dashboardId` (for a SQL dashboard task) - `filePath` (for a SQL file task) - `notebookPath` (for a notebook task) - `mainClassName` (for a Spark JAR task) - `pythonFile` (for a Spark JAR task) - `projectDirectory` (for a dbt task) - `commands` (for a dbt task) - `packageName` (for a Python wheel task) - `entryPoint` (for a Python wheel task) - `pipelineId` (for a pipeline task) - `queryIds` (for a SQL query task) - `alertId` (for a SQL alert task) | - `taskDependencies` - `multitaskParentRunId` - `orgId` - `idInJob` - `jobId` - `jobTerminalState` - `taskKey` - `jobTriggerType` - `jobTaskType` - `runId` - `runCreatorUserName` |
| `runSucceeded` | A job run is successful. | - `idInJob` - `jobId` - `jobTriggerType` - `orgId` - `runId` - `jobClusterType` - `jobTaskType` - `jobTerminalState` - `runCreatorUserName` - `clusterId` - `jobRunId` - `multitaskParentRunId` - `parentRunId` - `repairId` - `taskDependencies` - `taskDependencyType` - `taskKey` |
| `runTriggered` | A job schedule is triggered automatically according to its schedule or trigger. | - `jobId` - `jobTriggeredType` - `runId` - `jobTriggerType` - `runCreatorUserName` |
| `sendRunWebhook` | A webhook is sent either when the job begins, completes, or fails. | - `orgId` - `jobId` - `jobWebhookId` - `jobWebhookEvent` - `runId` |
| `setTaskValue` | A user sets values for a task. | - `run_id` - `key` |
| `submitRun` | A user submits a one-time run via the API. | - `run_name` - `spark_python_task` - `existing_cluster_id` - `notebook_task` - `timeout_seconds` - `libraries` - `new_cluster` - `spark_jar_task` - `access_control_list` - `email_notifications` - `git_source` - `idempotency_token` - `run_as` - `tasks` - `workflow_context` |
| `update` | A user edits a job's settings. | - `job_id` - `fields_to_remove` - `new_settings` |
