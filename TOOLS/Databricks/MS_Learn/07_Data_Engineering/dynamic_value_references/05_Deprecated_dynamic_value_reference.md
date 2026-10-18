---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dynamic_value_references/05_Deprecated_dynamic_value_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic value references - Deprecated dynamic value references

[← SQL output options](<04_SQL_output_options.md>) · [overview ↑](<_index.md>) · section 5/5 of [Dynamic value references](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use dynamic value references in Lakeflow Jobs to pass job run context, such as the job ID, run ID, start time, parameters, and task state, into a job's tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following dynamic value references are deprecated. The recommended replacement reference is included in the description of each variable.

| Variable | Description |
| --- | --- |
| `{{job_id}}` | The unique identifier assigned to a job. Use `job.id` instead. |
| `{{run_id}}` | The unique identifier assigned to a task run. Use `task.run_id` instead. |
| `{{start_date}}` | The date a task run started. The format is YYYY-MM-DD in the UTC timezone. Use `job.start_time.<argument>` instead. |
| `{{start_time}}` | The timestamp of the run's start of execution after the cluster is created and ready. The format is milliseconds since UNIX epoch in the UTC timezone, as returned by `System.currentTimeMillis()`. Use `job.start_time.<format>` instead. |
| `{{task_retry_count}}` | The number of retries attempted to run a task if the first attempt fails. The value is 0 for the first attempt and increments with each retry. Use `task.execution_count` instead. |
| `{{parent_run_id}}` | The unique identifier assigned to the run of a job with multiple tasks. Use `job.run_id` instead. |
| `{{task_key}}` | The unique name assigned to a task that's part of a job with multiple tasks. Use `task.name` instead. |
