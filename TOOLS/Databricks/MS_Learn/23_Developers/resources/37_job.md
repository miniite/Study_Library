---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/37_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job

[← instance\_pool - instance\_pool.preloaded\_docker\_images](<36_instance_pool_instance_pool_preloa.md>) · [job - job.continuous →](<38_job_job_continuous.md>) · section 37/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 37/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The job resource allows you to define [jobs and their corresponding tasks](https://docs.databricks.com/api/workspace/jobs/create) in your bundle.

Jobs are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.jobs](https://databricks.github.io/cli/python/databricks.bundles.jobs.html).

For information about jobs, see [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>). For a tutorial that uses a Declarative Automation Bundles template to create a job, see [Develop a job with Declarative Automation Bundles](<../jobs_tutorial/_index.md>).

```yaml
jobs:
  <job-name>:
    <job-field-name>: <job-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `budget_policy_id` | String | The id of the user-specified budget policy to use for this job. If not specified, a default budget policy may be applied when creating or modifying the job. See `effective_budget_policy_id` for the budget policy used by this workload. *Added in Databricks CLI version 0.231.0* |
| `continuous` | Map | An optional continuous property for this job. The continuous property will ensure that there is always one run executing. Only one of `schedule` and `continuous` can be used. Pipelines started by a continuous job also run continuously, regardless of their own pipeline mode setting. See [continuous](#job-continuous). |
| `deployment` | Map | Deployment information for jobs managed by external sources. See [deployment](#job-deployment). |
| `description` | String | An optional description for the job. The maximum length is 27700 characters in UTF-8 encoding. |
| `email_notifications` | Map | An optional set of email addresses that is notified when runs of this job begin or complete as well as when this job is deleted. See [email\_notifications](#job-email_notifications). |
| `environment_variables` | Sequence | (Beta) Named environment-variable entries that tasks can reference by key. Each entry's `spec` holds inline variables and optional `.env` files. A maximum of 10 entries can be specified per job, and a task can reference at most one entry. See [environment\_variables](#job-environment_variables). *Added in Databricks CLI version 1.20.0* |
| `environments` | Sequence | A list of task execution environment specifications that can be referenced by serverless tasks of this job. An environment is required to be present for serverless tasks. For serverless notebook tasks, the environment is accessible in the notebook environment panel. For other serverless tasks, the task environment is required to be specified using environment\_key in the task settings. See [environments](#job-environments). |
| `format` | String | Deprecated. The format of the job. |
| `git_source` | Map | An optional specification for a remote Git repository containing the source code used by tasks. See [job.git\_source](#job-git_source). **Important:** The `git_source` field and task `source` field set to `GIT` are not recommended for bundles, because local relative paths may not point to the same content in the Git repository, and bundles expect that a deployed job has the same content as the local copy from where it was deployed. Instead, clone the repository locally and set up your bundle project within this repository, so that the source for tasks are the workspace. |
| `health` | Map | An optional set of health rules that can be defined for this job. See [health](#job-health). |
| `job_clusters` | Sequence | A list of job cluster specifications that can be shared and reused by tasks of this job. See [job\_clusters](#job-job_clusters). |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `max_concurrent_runs` | Integer | An optional maximum allowed number of concurrent runs of the job. Set this value if you want to be able to execute multiple runs of the same job concurrently. |
| `name` | String | An optional name for the job. The maximum length is 4096 bytes in UTF-8 encoding. |
| `notification_settings` | Map | Optional notification settings that are used when sending notifications to each of the `email_notifications` and `webhook_notifications` for this job. See [notification\_settings](#job-notification_settings). |
| `parameters` | Sequence | Job-level parameter definitions. See [job.parameters](#job-parameters). |
| `performance_target` | String | Defines how performant or cost efficient the execution of the run on serverless should be. *Added in Databricks CLI version 0.241.0* |
| `permissions` | Sequence | The job's permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). |
| `queue` | Map | The queue settings of the job. See [queue](#job-queue). |
| `run_as` | Map | The identity that the job runs as. This field indicates the explicit configuration of `run_as` for the job. If not specified, the job runs as the user who created the job. Specify exactly one of `user_name`, `service_principal_name`, or `group_name`. If more than one is specified, an error is thrown. See [Set Run as to a group](<../../07_Data_Engineering/privileges_e21d18/_index.md>). |
| `schedule` | Map | An optional periodic schedule for this job. The default behavior is that the job only runs when triggered by clicking “Run Now” in the Jobs UI or sending an API request to `runNow`. See [schedule](#job-schedule). |
| `tags` | Map | A map of tags associated with the job. These are forwarded to the cluster as cluster tags for jobs clusters, and are subject to the same limitations as cluster tags. A maximum of 25 tags can be added to the job. |
| `tasks` | Sequence | A list of task specifications to be executed by this job. See [Add tasks to jobs in Declarative Automation Bundles](<../job_task_types.md>). *Added in Databricks CLI version 0.237.0* |
| `timeout_seconds` | Integer | An optional timeout applied to each run of this job. A value of `0` means no timeout. |
| `trigger` | Map | A configuration to trigger a run when certain conditions are met. See [trigger](#job-trigger). |
| `triggers` | Sequence | (Beta) A list of triggers attached to this job. A run starts when any active trigger evaluates to true. Cannot be set in the same request as the legacy `schedule`, `trigger`, or `continuous` fields. Gated behind the "Multiple Triggers" feature preview. See [job.triggers](#job-triggers). *Added in Databricks CLI version 1.13.0* |
| `usage_policy_id` | String | The ID of the serverless usage policy to use for this job. *Added in Databricks CLI version 0.273.0* |
| `webhook_notifications` | Map | A collection of system notification IDs to notify when runs of this job begin or complete. See [webhook\_notifications](#job-webhook_notifications). |
