---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/53_job_run"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job\_run

[← job - job.webhook\_notifications](<52_job_job_webhook_notifications.md>) · [mcp\_service →](<54_mcp_service.md>) · section 53/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 53/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The job\_run resource triggers a run of an existing job as part of bundle deployment. Unlike a [job](#jobs), which defines a job, a job run references an existing job by ID.

Job runs are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.job\_runs](https://databricks.github.io/cli/python/databricks.bundles.job_runs.html).

Note

Using Declarative Automation Bundles to define job runs is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.7.0*

```yaml
job_runs:
  <job_run-name>:
    <job_run-field-name>: <job_run-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `job_id` | Integer | Required. The ID of the job to run. *Added in Databricks CLI version 1.7.0* |
| `job_parameters` | Map | The job-level parameters used in the run, for example `param: overriding_val`. *Added in Databricks CLI version 1.7.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.7.0* |
| `only` | Sequence | A list of task keys to run inside of the job. If this field is not provided, all tasks in the job are run. Prefix a task key with `+` to also run its upstream tasks, or suffix it with `+` to also run its downstream tasks. For example, `+my_task` runs `my_task` and everything upstream of it, `my_task+` runs `my_task` and everything downstream of it, and `+my_task+` runs both. A task key with no `+` runs only that task. *Added in Databricks CLI version 1.7.0* |
| `performance_target` | String | The performance mode on a serverless job. The performance target determines the level of compute performance or cost-efficiency for the run, and overrides the performance target defined at the job level. Valid values are `STANDARD`, which enables cost-efficient execution of serverless workloads, and `PERFORMANCE_OPTIMIZED`, which prioritizes fast startup and execution times through rapid scaling and optimized cluster performance. *Added in Databricks CLI version 1.7.0* |
| `pipeline_params` | Map | The refresh settings for a pipeline task in the run. See [job\_run.pipeline\_params](#job_run-pipeline_params). *Added in Databricks CLI version 1.7.0* |
| `queue` | Map | The queue settings of the run. Set `enabled` to `true` to enable queueing for the run. *Added in Databricks CLI version 1.7.0* |

### job\_run.pipeline\_params

**`Type: Map`**

The refresh settings for a pipeline task in the run.

*Added in Databricks CLI version 1.7.0*

| Key | Type | Description |
| --- | --- | --- |
| `full_refresh` | Boolean | Whether to trigger a full refresh on the Spark declarative pipeline. *Added in Databricks CLI version 1.7.0* |
| `full_refresh_selection` | Sequence | (Beta) A list of tables to update with a full refresh. *Added in Databricks CLI version 1.7.0* |
| `refresh_flow_selection` | Sequence | (Beta) The flow names to selectively refresh. These are unioned with the other selective refresh options, `refresh_selection` and `full_refresh_selection`, to determine the final set of flows to refresh. *Added in Databricks CLI version 1.7.0* |
| `refresh_selection` | Sequence | (Beta) A list of tables to update without a full refresh. *Added in Databricks CLI version 1.7.0* |
| `reset_checkpoint_selection` | Sequence | (Beta) A list of streaming flows for which to reset checkpoints without clearing data. *Added in Databricks CLI version 1.7.0* |

#### Example

The following example triggers a run of an existing job, overriding one job parameter and limiting the run to a single task and its upstream tasks:

```yaml
resources:
  job_runs:
    my_job_run:
      job_id: 123456789
      job_parameters:
        catalog: main
      only:
        - +my_task
```
