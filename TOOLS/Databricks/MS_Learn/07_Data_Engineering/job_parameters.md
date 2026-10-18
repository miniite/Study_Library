---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/job_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/job-parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure job parameters

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/job-parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure job parameters in Lakeflow Jobs: key-value pairs with static or dynamic defaults that are pushed down to tasks and can be overridden per run.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/job-parameters](https://learn.microsoft.com/en-us/azure/databricks/jobs/job-parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure job parameters in the Azure Databricks workspace UI, or add them to the JSON and YAML definitions used with the REST API, CLI, and Declarative Automation Bundles. See [Jobs API](https://docs.databricks.com/api/workspace/jobs), [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), and [What are Declarative Automation Bundles?](<../23_Developers/bundles_ac2b9f.md>).

## What are job parameters?

Job parameters are key-value pairs that allow you to parameterize jobs with default static or dynamic values. You can optionally override parameters configured in a job when triggering a new run. See [Run a job with different parameters](#run-with).

Job parameter keys can only contain `_ - .` or alphanumeric characters. Parameter values are set as strings or dynamic value references. See [Dynamic value references](<dynamic_value_references/_index.md>).

Note

A job parameter value can be any valid JSON, including arrays. For how tasks consume JSON-array parameters, see [Configure task parameters](<task_parameters.md>).

## Add or edit job parameters

Use the **Job parameters** dialog to add new parameters, edit existing parameter keys and values, or delete parameters.

To edit parameters with the workspace UI, select an existing job using the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.
4. In the **Job details** sidebar, click **Edit parameters**. The **Job parameters** dialog appears.
5. Add or edit parameters using **Key** and **Value** fields.
6. Click the ![Trash](<../_media/trash_icon_0e2a4a_62d2d7.png>) to remove a parameter.
7. Click **Save** to apply your changes.

Note

Click **{ }** to list available dynamic value references. Select an option from the list to insert it into the **Value** field.

## Job parameter pushdown

Job parameters are pushed to different task types in different ways. To understand how they are passed, and how to access them within the task, see [Access parameter values from a task](<parameter_use.md>).

Important

For tasks that take key-value parameters, job parameters are pushed down automatically, and if a job parameter and a task parameter share a key, the job parameter takes precedence. Tasks that take JSON-array parameters don't receive job parameters automatically; reference them explicitly with `{{job.parameters.<name>}}`. See [Configure task parameters](<task_parameters.md>).

## Run a job with different parameters

You can override configured job parameters or add new ones when you run a job with different parameters. See [Run a job with different settings](<run_now.md#with-different-params>).

You can also override job parameters when you repair a job run. See [Re-run failed and skipped tasks](<repair_job_failures.md#repair-run>).
