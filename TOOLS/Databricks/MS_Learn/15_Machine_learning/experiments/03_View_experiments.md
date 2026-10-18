---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/experiments/03_View_experiments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Organize training runs with MLflow experiments - View experiments

[← Create notebook experiment](<02_Create_notebook_experiment.md>) · [Manage experiments →](<04_Manage_experiments.md>) · section 3/4 of [Organize training runs with MLflow experiments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create and manage MLflow experiments to organize agent traces, LLM application evaluations, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments](https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each experiment that you have access to appears on the experiments page. From this page, you can view any experiment. Click on an experiment name to display the experiment details page.

Additional ways to access the experiment details page:

- You can access the experiment details page for a workspace experiment from the workspace menu.
- You can access the experiment details page for a notebook experiment from the notebook.

To search for experiments, type text in the **Filter experiments** field and press **Enter** or click the magnifying glass icon. The experiment list changes to show only those experiments that contain the search text in the **Name** or **Location** columns.

For advanced usage, you can enter a search query for `` tags.`mlflow.note.content` `` to search based on the **Description** column. For further details on syntax, see [Search Experiments](https://mlflow.org/docs/latest/ml/search/search-experiments/). Please note that unlike searching for **Name** or **Location**, searching through tags requires you to manually construct the search query with an identifier and comparator. It will not directly return all results that contain the search text.

Click the name of any experiment in the table to display its experiment details page:

![View experiment](<../../_media/quick_start_nb_experiment_2830b1_318904.png>)

The experiment details page lists all runs associated with the experiment. From the table, you can open the run page for any run associated with the experiment by clicking its **Run Name**. The **Source** column gives you access to the notebook version that created the run. You can also search and [filter](<../runs/02_Filter_runs.md#filter-runs>) runs by metrics or parameter settings.

### View workspace experiment

1. Click ![Workspace Icon](<../../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar.
2. Go to the folder containing the experiment.
3. Click the experiment name.

### View notebook experiment

In the notebook's right sidebar, click the **Experiment** icon ![Experiment icon](<../../_media/experiment_056531_e91b29.png>).

The Experiment Runs sidebar appears and shows a summary of each run associated with the notebook experiment, including run parameters and metrics. At the top of the sidebar is the name of the experiment that the notebook most recently logged runs to (either a notebook experiment or a workspace experiment).

![View run parameters and metrics](<../../_media/mlflow_notebook_revision_3d6517_57aff5.png>)

From the sidebar, you can navigate to the experiment details page or directly to a run.

- To view the experiment, click ![External Link](<../../_media/external_link_e1f567_81effc.png>) at the far right, next to **Experiment Runs**.
- To display a [run](<../runs/_index.md>), click the name of the run.
