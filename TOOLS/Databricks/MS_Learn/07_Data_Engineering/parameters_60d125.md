---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters_60d125"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parameterize jobs

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Parameterize Lakeflow Jobs using job parameters, task parameters, dynamic value references, and task values to pass values into and between tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/parameters](https://learn.microsoft.com/en-us/azure/databricks/jobs/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Parameters let you pass values into a job and its tasks and reference values between tasks. This article introduces the parameter types available in Lakeflow Jobs and how to configure them in the UI. You must also update the source code assets you configure as tasks to reference parameters. Parameter references vary by language and task type. See [Access parameter values from a task](<parameter_use.md>).

The following are foundational concepts for understanding parameters for jobs:

- **Job parameter**: A key-value pair defined at the job level and pushed down to tasks. See [Configure job parameters](<job_parameters.md>).
- **Task parameter**: A key-value pair or JSON array defined at the task level. See [Configure task parameters](<task_parameters.md>).
- **Dynamic value references**: A syntax for referencing job conditions, metadata, and parameters when configuring tasks. See [Dynamic value references](<dynamic_value_references/_index.md>).
- **Task values**: A syntax for capturing and referencing values generated during task runs. See [Use task values to pass information between tasks](<task_values.md>).
- **Access parameter values in code**: How to read parameter values from inside your task code, by task type. See [Access parameter values from a task](<parameter_use.md>).

Note

To pass deployment-specific configuration to application code as environment variables instead of parameters, use environment variables for serverless jobs. See [Configure environment variables for serverless jobs](<environment_variables/_index.md>).

## What you can do with parameters

Add parameters to jobs and tasks for advanced use cases including the following:

- Add extensible logic to code assets.
- Conditionalize runs.
- Reference common parameters across multiple tasks.
- Use information generated in one task in another task.
- Reference metadata and state information in the job run.

## Job parameters vs. task parameters

Job parameters are key-value pairs defined at the job level. You can override the default settings for job parameters when you **Run now with different parameters** or trigger a job run using the REST API. Job parameters are pushed down to tasks that use key-value parameters. Other tasks can reference job parameters using dynamic value references.

Note

Any user with `CAN MANAGE RUN` permission or higher on a job can override job parameter values for a manual run using **Run now with different parameters**. A default parameter value is not a security control. To prevent changes, restrict the job's [permissions](<../26_Security_compliance/access_control/_index.md>).

Task parameters are key-value pairs or JSON arrays defined at the task level. Each task type passes task values to the configured code assets differently. For example, notebook tasks use the `dbutils.widgets` submodule, while Python scripts pass values as arguments to the script as if it were being called from the command line. Downstream tasks can reference task parameters from upstream tasks using dynamic value references. See [Access parameter values from a task](<parameter_use.md>).

Note

Some tasks do not have a dedicated **Parameters** field, but allow references to task values or dynamic value references within other fields. See [Examples of parameterized dbt commands](<dbt.md#parameters>) and [Add branching logic to a job with the If/else task](<if_else.md>).

## Build workflows using dynamic values

Task parameters set with static values can only be overridden by updating the task definition. Setting a static value for a job parameter is just configuring a default value, which you can override when you **Run now with different parameters** or trigger a job run using the REST API.

Use dynamic value references when defining task parameters to implement patterns such as the following:

- Use a job parameter as the `output_table` for one task and the `input_table` for another.
- Capture the output of a notebook query as a list and loop over it in a **For each** task.
- Creating forking logic based on the number of records processed using an **If/else condition** task.
- Refer to parameters from other tasks.

See [Dynamic value references](<dynamic_value_references/_index.md>).
