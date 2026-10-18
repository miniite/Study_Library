---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/if_else"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/if-else"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add branching logic to a job with the If/else task

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/if-else)

<!-- explainer:start -->
> **From Microsoft Learn** - Add branching logic to a Lakeflow Job with the If/else task, using boolean conditions on job or task state, parameters, and task values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/if-else](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/if-else); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `If/else condition` task to add boolean conditional logic to task graphs. These tasks consist of a boolean operator and a pair of operands, where the operands might reference the job or task state using configured or dynamic parameters or task values. See [Parameterize jobs](<parameters_60d125.md>).

For example, suppose you have a task named `process_records` that maintains a count of records that are not valid in a value named `bad_records`, and you want to branch processing when you encounter bad records. To add this logic to your workflow, you can create an `If/else condition` task with an expression like `{{tasks.process_records.values.bad_records}} > 0`. You can then add dependent tasks based on the results of the condition.

After a job run containing an `If/else condition` task, you can view the result and the expression evaluation details when you view the job run details in the UI. See [View job run details](<monitor/_index.md>).

Note

- Numeric and non-numeric values are handled differently depending on the boolean operator:
  - The `==` and `!=` operators perform string comparison of their operands. For example, `12.0 == 12` evaluates to false.
  - The `>`, `>=`, `<`, and `<=` operators perform numeric comparisons of their operands. For example, `12.0 >= 12` evaluates to true, and `10.0 >= 12` evaluates to false.
  - Only numeric, string, and boolean values are allowed when referencing [task values](<task_values.md>) in an operand. Any other types cause the condition expression to fail. Non-numeric value types are serialized to strings and are treated as strings in `If/else condition` expressions. For example, if a task value is set to a boolean value, it is serialized to `"true"` or `"false"`.

## Configure an If/else task

Add an `If/else condition` task from the **Tasks** tab in the Jobs UI by doing the following:

1. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter a name into the **Task name** field.
3. In the **Type** drop-down menu, select `If/else condition`.
4. Enter the operand to be evaluated in the first **Condition** text box. The operand can reference any of the following:
   - A job parameter variable, for example `{{job.parameters.<name>}}`.
   - A task parameter variable.
   - A task value, for example `{{tasks.<task_name>.values.<value_name>}}`.
5. Select a boolean operator from the drop-down menu.
6. In the second **Condition** text box, enter the value for evaluating the condition.
7. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
8. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Configure dependencies on an If/else condition

Configure dependencies on the `If/else condition` task from the tasks graph in the **Tasks** tab by doing the following:

1. Select the `If/else condition` task in the tasks graph and click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter details for the task. The **Depends on** field defaults to `<task-name> (true)` where `<task-name>` is the name of the `If/else condition` task.
   - Select `<task-name> (false)` to configure a task that runs on a false condition evaluation.

You can configure multiple tasks to run in serial or parallel based on the outcome of an `If/else condition`. Consider configuring `Run if dependencies` if you need conditionalized runs based on upstream task failures. See [Configure task dependencies](<run_if.md>).

Note

An `If/else condition` task fails if the upstream task that provides its condition value is disabled. See [Limitations](<disabled_tasks.md#limitations>).

## Additional resources

- [Condition task](<../23_Developers/job_task_types.md#condition>): Define a condition task as code with Declarative Automation Bundles.
- [Configure task dependencies](<run_if.md>): Set run-if dependencies for conditional runs.
- [Use task values to pass information between tasks](<task_values.md>): Use task values to pass data between tasks.
