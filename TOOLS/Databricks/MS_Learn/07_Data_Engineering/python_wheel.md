---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_wheel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-wheel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python wheel task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-wheel)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a Python wheel task in a Lakeflow Job to deploy code packaged as a Python wheel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-wheel](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-wheel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Python wheel task type to deploy code packaged as a Python wheel.

## Requirements

- You must upload your Python wheel file to a location or repository compatible with your compute configuration.
- You must know the name and entry point defined in the `setup.py` file. For an example `setup.py`, see [Use a Python wheel file in Lakeflow Jobs](<use_python_wheels_in_workflows.md>).

## Configure a Python wheel task

Note

The jobs UI displays options dynamically based on other configured settings.

Add a `Python wheel` task from the **Tasks** tab in the Jobs UI by doing the following:

1. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter a name into the **Task name** field.
3. In the **Type** drop-down menu, select `Python wheel`.
4. In the **Package name** field, enter the value assigned to the `name` variable in `setup.py`.
5. In the **Entry Point** field, enter the function that runs the logic in the wheel. This function must be defined as a key in the `entry_points` dictionary in `setup.py`.
6. Use **Compute** to select or configure a cluster that supports the logic in your wheel.
7. If you use `Serverless` compute, use the **Environment and Libraries** field to select, edit, or add a new environment. See [Configure the serverless environment](<../18_Compute/dependencies/_index.md>).
8. For all other compute configurations, click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add** under **Dependent libraries**. The **Add dependent library** dialogue appears.
   - You can select an existing Python wheel or upload a new Python wheel file.
   - You must store wheel files in a location supported by your compute configurations. See [Python library support](<../18_Compute/libraries/01_Compute_scoped_libraries.md#python-library-support>).
   - Each **Library Source** has a different flow for selecting or uploading a wheel. See [Install libraries](<../18_Compute/libraries/_index.md>).
9. (Optional) Configure **Parameters**. You can use either **Positional arguments** or **Keyword arguments**. See [Configure task parameters](<task_parameters.md>).
10. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
11. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Additional resources

- [Python wheel task](<../23_Developers/job_task_types.md#python-wheel-task>): Define a Python wheel task as code with Declarative Automation Bundles.
- [Use a Python wheel file in Lakeflow Jobs](<use_python_wheels_in_workflows.md>): Use a Python wheel in a workflow.
- [Configure task parameters](<task_parameters.md>): Pass parameters to the task.
