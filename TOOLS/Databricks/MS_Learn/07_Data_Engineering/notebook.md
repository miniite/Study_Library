---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/notebook)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a notebook task in a Lakeflow Job to run a Azure Databricks notebook from the workspace or a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/notebook](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the notebook task to deploy Databricks notebooks.

## Requirements

- Your notebook must be in a location accessible by the user configuring the job.

## Configure a notebook task

Note

The jobs UI displays options dynamically based on other configured settings.

To begin the flow to configure a `Notebook` task:

1. Navigate to the **Tasks** tab in the Jobs UI.
2. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
3. Enter a name into the **Task name** field.
4. In the **Type** drop-down menu, select `Notebook`.

## Configure the source

In the **Source** drop-down menu, select a location for the notebook using one of the following options.

### Workspace

Use **Workspace** to configure a notebook stored in the workspace by completing the following steps:

1. Click the **Path** field. The **Select Notebook** dialog appears.
2. Browse to the notebook, click to highlight the file, and click **Confirm**.

Note

You can use this option to configure a task for a notebook stored in a Databricks Git folder. Databricks recommends using the **Git provider** option and a remote Git repository for versioning assets scheduled with jobs.

### Git provider

Use **Git provider** to configure a notebook in a remote Git repository.

The options displayed by the UI depend on whether or not you have already configured a Git provider elsewhere. Only one remote Git repository can be used for all tasks in a job. See [Use Git with Lakeflow Jobs](<git/_index.md>).

Important

Notebooks created by Lakeflow Jobs that run from remote Git repositories are ephemeral and cannot be relied upon to track MLflow runs, experiments, or models. When creating a notebook from a job, use a [workspace MLflow experiment](<../15_Machine_learning/experiments/_index.md>) (instead of a notebook MLflow experiment) and call `mlflow.set_experiment("/path/to/experiment")` in the workspace notebook before running any MLflow tracking code. For more details, see [Prevent data loss in MLflow experiments](<../23_Developers/limits/_index.md>).

The **Path** field appears after you have configured a git reference.

Enter the relative path for your notebook, such as `etl/bronze/ingest.py`.

Important

When you enter the relative path, don't begin with `/` or `./`. For example, if the absolute path for the notebook you want to access is `/etl/bronze/ingest.py`, enter `etl/bronze/ingest.py` in the **Path** field.

## Configure compute and dependent libraries

Note

You can select a SQL warehouse as the compute for a notebook task only when the notebook is written entirely in SQL and SQL is set as its [default language](<../20_Notebooks/notebooks_code/_index.md>). If the notebook uses another default language or mixes languages, select a cluster or other supported compute instead.

1. Use **Compute** to select or configure a cluster that supports the logic in your notebook.
2. If you use `Serverless` compute, install libraries directly inside notebook, using the Environment pane or using `%pip install`. See [Configure the serverless environment](<../18_Compute/dependencies/_index.md>).
3. For all other compute configurations, click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add** under **Dependent libraries**. The **Add dependent library** dialogue appears.
   - You can select an existing library or upload a new library.
   - You can only use libraries stored in a location supported by your compute configurations. See [Python library support](<../18_Compute/libraries/01_Compute_scoped_libraries.md#python-library-support>).
   - Each **Library Source** has a different flow for selecting or uploading a library. See [Install libraries](<../18_Compute/libraries/_index.md>).

## Finalize job configuration

1. (Optional) Configure **Parameters** as key-value pairs that can be accessed in the notebook using `dbutils.widgets`. See [Configure task parameters](<task_parameters.md>).
2. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
3. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Visual data prep

**Visual data prep** in the task **Type** drop-down creates a notebook task for a visual data prep file. You build these files on a visual canvas in Lakeflow Designer, which saves each one as a notebook named `<name>.designer.ipynb`. To run one as a job, add a notebook task and select its `.designer.ipynb` file as the source. See [Lakeflow Designer](<designer.md>).

## Limitations

Total notebook cell output (the combined output of all notebook cells) is subject to a 30MB size limit. Additionally, individual cell output is subject to an 8MB size limit. If total cell output exceeds 30MB in size, or if the output of an individual cell is larger than 8MB, the run is canceled and marked as failed.

If you need help finding cells near or beyond the limit, run the notebook against an all-purpose cluster and use this [notebook autosave technique](https://learn.microsoft.com/en-us/azure/databricks/kb/notebooks/notebook-autosave).

## Additional resources

- [Notebook task](<../23_Developers/job_task_types.md#notebook-task>): Define a notebook task as code with Declarative Automation Bundles.
- [Use Git with Lakeflow Jobs](<git/_index.md>): Version notebooks with a Git provider.
- [Configure task parameters](<task_parameters.md>): Pass parameters to the notebook.
