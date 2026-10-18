---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/for_each"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/for-each"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a For each task to run another task in a loop

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/for-each)

<!-- explainer:start -->
> **From Microsoft Learn** - Run a Lakeflow Job task in a loop with the For each task, passing different parameters to each iteration and running iterations concurrently.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/for-each](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/for-each); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `For each` task to run a nested task in a loop, passing a different set of [parameters](#parameter-passing) to each iteration of the task.

Adding the `For each` task to a job requires defining two tasks: The `For each` task and a *nested task*. The nested task is the task to run for each iteration of the `For each` task and is one of the standard Lakeflow Jobs task types. You cannot add another `For each` task as the nested task.

For example, you could use the `For each` task to perform a common set of transformations on multiple tables, passing a table name from a list of table names to each iteration of the task.

Nested tasks that do not have dependencies on each other can be run concurrently.

## Add the `For each` task to a job

You can add a `For each` task when you create a job or edit a task in an existing job. To configure a `For each` task:

1. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter a name into the **Task name** field.
3. In the **Type** drop-down menu, select **For each**.
4. Enter a name for the task in the **Task name** field.
5. In the **Inputs** text box, define the values for the `For each` task to iterate on as a JSON formatted array of values. To learn more about passing parameters to the nested task, see [Parameter types for the `For each` task](#parameter-passing).
6. To optionally set the number of iterations that can run in parallel, enter a **Concurrency** value for the task. The default value is 1.
7. To optionally receive notifications for task start, success, or failure, click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add**. See [Add notifications on a job](<notifications.md>).
8. To complete the configuration of the `For each` task and add a nested task to run for each iteration, click **Add a task to loop over**.
9. Select a task type and configuration options for the nested task. Nested tasks are standard task types and have the same configuration options. See [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).
10. To reference parameters passed from the `For each` task, click **Parameters**. Use the `{{input}}` reference to set the value to the array value of each iteration or `{{input.<key>}}` to reference individual object fields when you iterate over a list of objects.

    ![Add a nested task to a For each task](<../_media/for_each_add_nested_task_bb6b2c_71d0af.png>)
11. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
12. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Switch between the `For each` task and the nested task

The `For each` task appears in the Jobs UI as a node with the nested task node inside the `For each` node. To switch between the `For each` task and the nested task, click the respective nodes.

![Jobs UI DAG view switch to For each task](<../_media/for_each_dag_view_foreach_task_2c7bce_3e9790.png>)

![Jobs UI DAG view switch to nested task](<../_media/for_each_dag_view_nested_task_84047b_d60a5d.png>)

## Parameter types for the `For each` task

The `For each` task passes parameters to each iteration of the nested task. The input is an array of objects, and each object is passed to an iteration of the nested task. There are multiple ways to create the inputs that the task uses: JSON formatted arrays, task values, or job parameters.

Note

Parameters are limited to 5,000 characters in the UI directly, or 48 KB if you use task value references (where the value can be much larger than the size of the string that describes it), or 10,000 characters for the value of job parameters. If your parameters require more than 48 KB, you can pass a lookup to a larger config file. See [Use a lookup table for large parameter arrays](<for_each_lookup_example.md>).

### A JSON formatted array of values

When you create or edit a task, you can directly define an array of values for the nested task, using the **Inputs** text box. This can be an array of the following data types:

- Key-value pairs
- Strings, numbers, or Boolean types
- Arbitrarily complex JSON objects

For example, if you pass `[{"table": "sales"}, {"table": "orders"}]`, reference the field in the nested task with `{{input.table}}`.

The **Inputs** text box, and therefore JSON passed directly in this box, is limited to 5,000 characters.

### Task value references

You can pass task values from a preceding task. To reference passed task values, use the `{{tasks.<task_name>.values.<task_value_name>}}` syntax to set the value in the **Inputs** text box. For example, if a task named `generate_countries_list` that precedes the `For each` task sets the following task value:

`dbutils.jobs.taskValues.set(key = "countries", value = countries_array)`

Then the `For each` task references the task value in the **Inputs** text box using the following syntax:

`{{tasks.generate_countries_list.values.countries}}`.

You can put up to 5,000 characters in the **Inputs** text box, but the values that the references represent are able to be up to 48 KB. To learn more about task values, see [Use task values to pass information between tasks](<task_values.md>).

### Job parameters

You can also use job parameters as input. To reference a job parameter, use the following syntax in the **Inputs** text box: `{{job.parameters.<name>}}`. For example, `{{job.parameters.countries}}`.

You can put up to 5,000 characters in the **Inputs** text box to reference job parameters. The job parameter values are limited to 10,000 characters. To learn more about job parameters, see [Configure job parameters](<job_parameters.md>).

## Reference a `For each` task in downstream tasks

The `For each` task is the top-level task, and downstream tasks can specify it as a dependency. A downstream task cannot set the nested task as a dependency directly, but it can reference the task values that the nested task set on each iteration, read as a single list ordered by iteration index. See [Read values from a `For each` task's iterations](<task_values.md#for-each-outputs>).

Note

A `For each` task fails if the upstream task that provides its input values is disabled. See [Limitations](<disabled_tasks.md#limitations>).

## Run and monitor a job with a `For each` task

Running a job with a `For each` task is identical to running any other job.

Viewing and managing job runs is also identical to any other job, except the task run history for a `For each` task, which is presented as a table of task iterations. See [View task run history for a `For each` task](<monitor/_index.md>).

## Tutorial

To build a metadata-driven job using a SQL task and a `For each` task, see [Use a control table to drive a `For each` job](<foreach_sql_lookup_tutorial/_index.md>).

## Additional resources

- [For each task](<../23_Developers/job_task_types.md#for-each>): Define a `For each` task as code with Declarative Automation Bundles.
- [Use a lookup table for large parameter arrays in a `For each` task](<for_each_lookup_example.md>): See a `For each` task example.
- [Use a control table to drive a `For each` job](<foreach_sql_lookup_tutorial/_index.md>): Follow the metadata-driven job tutorial.
