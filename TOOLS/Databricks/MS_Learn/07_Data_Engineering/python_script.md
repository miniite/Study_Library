---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_script"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-script"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python script task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-script)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a Python script task in a Lakeflow Job to run a Python file from the workspace, cloud storage, or a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-script](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/python-script); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Python script** task to run a Python file.

## Requirements

- You must upload your Python script to a location accessible to the user configuring the job. Databricks recommends using workspace files for Python scripts. See [What are workspace files?](<../06_Data_guides/workspace.md>).

## Configure a Python script task

Note

The jobs UI displays options dynamically based on other configured settings.

Databricks recommends against storing code or data using DBFS root or mounts. Instead, you can migrate Python scripts to workspace files or volumes or use URIs to access cloud object storage.

To begin the flow to configure a `Python script` task:

1. Navigate to the **Tasks** tab in the Jobs UI.
2. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
3. Enter a name into the **Task name** field.
4. In the **Type** drop-down menu, select `Python script`.

## Configure the source

In the **Source** drop-down menu, select a location for the Python script using one of the following options.

### Workspace

Use **Workspace** to configure a Python script stored using workspace files.

1. Click the **Path** field. The **Select Python File** dialog appears.
2. Browse to the Python script, click to highlight the file, and click **Confirm**.

Note

You can use this option to configure a task on a Python script stored in a Databricks Git folder. Databricks recommends using the **Git provider** option and a remote Git repository to version assets scheduled with jobs.

### DBFS/ADLS

Use **DBFS/ADLS** to configure a Python script stored in a volume, cloud object storage location, or the DBFS root.

Databricks recommends storing Python scripts in Unity Catalog volumes or cloud object storage.

In the **Path** field, enter the URI to your Python script. For example, `dbfs:/path/to/script.py` or `abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/script.py`.

### Git provider

Use **Git provider** to configure a Python script stored in a remote Git repository.

The options displayed by the UI depend on whether or not you have already configured a Git provider elsewhere. Only one remote Git repository can be used for all tasks in a job. See [Use Git with Lakeflow Jobs](<git/_index.md>).

The **Path** field appears after you have configured a git reference.

Enter the relative path for your Python script, such as `etl/bronze/ingest.py`.

Important

When you enter the relative path, don't begin with `/` or `./`. For example, if the absolute path for the Python code you want to access is `/etl/bronze/ingest.py`, enter `etl/bronze/ingest.py` in the **Path** field.

## Configure compute and dependent libraries

1. Use **Compute** to select or configure a cluster that supports the logic in your script.
2. If you use `Serverless` compute, use the **Environment and Libraries** field to select, edit, or add a new environment. See [Configure the serverless environment](<../18_Compute/dependencies/_index.md>).
3. For all other compute configurations, click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add** under **Dependent libraries**. The **Add dependent library** dialog appears.
   - You can select an existing library or upload a new library.
   - You can only use libraries stored in a location supported by your compute configurations. See [Python library support](<../18_Compute/libraries/01_Compute_scoped_libraries.md#python-library-support>).
   - Each **Library Source** has a different flow for selecting or uploading a library. See [Install libraries](<../18_Compute/libraries/_index.md>).

## Finalize job configuration

1. (Optional) Configure **Parameters** as a list of strings passed as CLI arguments to the Python script. See [Configure task parameters](<task_parameters.md>).
2. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
3. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Additional resources

- [Python script task](<../23_Developers/job_task_types.md#python-script-task>): Define a Python script task as code with Declarative Automation Bundles.
- [Configure task parameters](<task_parameters.md>): Pass parameters to your Python script as CLI arguments.
- [Python wheel task for jobs](<python_wheel.md>): Run packaged Python code with the related Python wheel task.
