---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/task_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/task-parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure task parameters

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/task-parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure task parameters in Lakeflow Jobs: task-level key-value pairs that can be static, dynamic, or set by upstream tasks and passed to your task code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/task-parameters](https://learn.microsoft.com/en-us/azure/databricks/jobs/task-parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Task parameters allow you to parameterize tasks using values that can be static, dynamic, or set by upstream tasks.

For information on using dynamic values, see [Dynamic value references](<dynamic_value_references/_index.md>).

For information on passing context between tasks, see [Use task values to pass information between tasks](<task_values.md>).

The assets configured by tasks use different syntax to refer to values passed as parameters. See [Access parameter values from a task](<parameter_use.md>).

To add, edit, or remove task parameters, edit the task in the Jobs UI. See [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

Note

Some tasks support parameterization but do not have parameter fields. See the following:

- [Examples of parameterized dbt commands](<dbt.md#parameters>)
- [Add branching logic to a job with the If/else task](<if_else.md>)

## Configure key-value parameters

Configure parameters for the following tasks as key-value pairs:

- Notebook
- Python wheel (only when configured with keyword arguments)
- SQL query or file
- Run Job

Job parameters are automatically pushed down to tasks that support key-value parameters. A warning is shown in the UI if you attempt to add a task parameter with the same key as a job parameter. See [Job parameter pushdown](<job_parameters.md#pushdown>).

## Configure JSON array parameters

Configure parameters for the following tasks as a JSON-formatted array of strings:

- Python script
- Python wheel (only when configured with positional arguments)
- JAR
- Spark Submit
- For each

The **For each** task iterates over this array to run conditionalized logic on the configured task.

All other task types pass the contents of the JSON-formatted array as arguments as if the configured code assets were being run from the command line.

Job parameters are not automatically pushed down to tasks that use JSON arrays. You can reference job parameters in the task JSON-formatted array using the dynamic value reference `{{job.parameters.<name>}}`.

Note

Job parameter values can include any valid JSON construct. This means that you can use dynamic value references to job parameters to conditionalize tasks.

For details about how to access parameters in your task code, see [Access parameter values from a task](<parameter_use.md>).
