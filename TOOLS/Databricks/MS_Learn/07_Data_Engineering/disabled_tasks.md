---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/disabled_tasks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/disabled-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disabled tasks in Lakeflow Jobs

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/disabled-tasks)

<!-- explainer:start -->
> **From Microsoft Learn** - Disabled tasks in a Lakeflow Job are skipped at run time but keep their configuration and history. See how they affect downstream tasks, repairs, and runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/disabled-tasks](https://learn.microsoft.com/en-us/azure/databricks/jobs/disabled-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A disabled task in a Azure Databricks Lakeflow job is skipped at run time without being removed from the job. Disabled tasks keep their configuration and run history, so you can re-enable them later without rebuilding the task.

## Downstream task behavior

When a job runs, Lakeflow Jobs evaluates each downstream task's **Run if** condition against its upstream tasks to decide whether to run, skip, or disable the task. Disabled tasks complete with a `Disabled` termination code.

If a downstream task's **Run if** condition can't be met because one or more parent tasks are disabled, Lakeflow Jobs also marks the downstream task as disabled for that run. Disabled downstream tasks show a ![Circle off large icon.](<../_media/circleofflargeicon_2a5443_38f5d5.svg>) in the upper-right corner of the Directed Acyclic Graph (DAG) view, so you can see the impact before starting a run.

The following table summarizes downstream behavior for each **Run if** condition when an upstream task is disabled. For the full list of **Run if** options, see [Configure task dependencies](<run_if.md>).

| Run if condition | Downstream task behavior when a parent task is disabled | Example |
| --- | --- | --- |
| **All succeeded** (default) | The downstream task does not run. A disabled parent task does not satisfy the `succeeded` requirement. | `A (disabled) → B`: `B` does not run. |
| **At least one succeeded** | The downstream task runs if at least one other parent task succeeded. If all other parent tasks failed or were disabled, the downstream task does not run. | `A (disabled)` and `C (succeeded) → B`: `B` runs. |
| **None failed** | The downstream task runs if at least one parent task completed without failure. If all parent tasks are disabled, the downstream task does not run. | `A (disabled)` and `C (skipped) → B`: `B` runs because no parent task failed. |
| **All done** | The downstream task runs normally. A disabled parent task is treated as done. | `A (disabled) → B`: `B` runs. |
| **At least one failed** | The downstream task runs if at least one other parent task failed. A disabled parent task is not treated as a failure. If no other parent task failed, the downstream task does not run. | `A (disabled)` and `C (failed) → B`: `B` runs. |
| **All failed** | The downstream task does not run. A disabled parent task is not treated as a failure. | `A (disabled) → B`: `B` does not run. |

Note

Only tasks that you explicitly disable have `disabled: true` in the job definition. Lakeflow Jobs determines downstream disablement at run creation time and doesn't persist it in the job settings.

## Disable a task

To disable or re-enable a task using the UI, see [Disable a task](<configure_task/_index.md>).

To disable a task through the API or a bundle:

Set `disabled: true` on the task in the job settings using the [Jobs REST API](https://docs.databricks.com/api/workspace/jobs), the Azure Databricks CLI, the Azure Databricks SDK, or a [Declarative Automation Bundles](<../23_Developers/jobs_tutorial/_index.md>):

```json
{
  "tasks": [
    {
      "task_key": "load_raw_data",
      "disabled": true,
      "notebook_task": {
        "notebook_path": "/Shared/etl/load_raw_data"
      }
    }
  ]
}
```

The `jobs/get` and `jobs/list` responses return `disabled: true` only for tasks that you explicitly disabled. Tasks disabled dynamically during a run aren't reflected in the stored job settings.

## Disabled tasks in repairs and partial runs

Disabled tasks behave differently in repair runs and partial runs than in a typical scheduled run:

- **Repairs:** Lakeflow Jobs uses the run state of each task to determine what to repair, not the task's disabled state. To force a disabled task to run as part of a repair, include it in `rerun_tasks` in the [repair request](https://docs.databricks.com/api/workspace/jobs/repairrun). See [Re-run failed and skipped tasks](<repair_job_failures.md#repair-run>).
- **Partial runs:** Disabled tasks aren't selected by default when you start a partial run, but you can select them to run once without re-enabling them in the job settings. Lakeflow Jobs runs exactly the tasks you select and doesn't apply **Run if** propagation during a partial run. When you use `+` modifiers in the `only` field to include upstream or downstream tasks, the expansion does not include disabled tasks. To include disabled tasks, you must add them explicitly.

## Limitations

Disabled tasks have the following limitations:

- An `If/else condition` task fails if the upstream task that provides its condition value is disabled.
- A `For each` task fails if the upstream task that provides its input values is disabled.
- Only user-disabled tasks appear as `disabled: true` in the job definition. To see which downstream tasks are affected before running the job, use the DAG view in the Jobs UI.
