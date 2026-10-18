---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/runs/01_View_run_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View training results with MLflow runs - View run details

[← overview](<_index.md>) · [Filter runs →](<02_Filter_runs.md>) · section 1/6 of [View training results with MLflow runs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can access a run either from its experiment details page or directly from the notebook that created the run.

From the [experiment details page](<../experiments/_index.md>), click the run name in the runs table.

![Open experiment run from experiment details page.](<../../_media/open_run_from_runs_table_e56ab9_5502a3.png>)

From the notebook, click the run name in the Experiment Runs sidebar.

![Open experiment run from notebook.](<../../_media/open_run_from_notebook_f8b958_1f6722.png>)

The [run screen](#run-details-screen) shows the run ID, the parameters used for the run, the metrics resulting from the run, and details about the run including a link to the source notebook. Artifacts saved from the run are available in the **Artifacts** tab.

![View run](<../../_media/quick_start_nb_run_b15b4a_dea237.png>)

### Code snippets for prediction

If you log a model from a run, the model appears in the **Artifacts** tab, along with code snippets illustrating how to load and use the model to make predictions on Spark and Pandas DataFrames. In [MLflow 3](<../mlflow_3_install/_index.md>), models are now their distinct first-class object rather than being logged as run artifact. For more information, see [Get started with MLflow 3 for models](<../mlflow_3_install/_index.md>).

![predict code snippets](<../../_media/model_snippets_9d27b0_c49db9.png>)

### View the notebook used for a run

To view the [version of the notebook](<../../20_Notebooks/notebook_version_history.md>) that created a run:

- On the experiment details page, click the link in the **Source** column.
- On the run page, click the link next to **Source**.
- From the notebook, in the Experiment Runs sidebar, click the **Notebook** icon ![Notebook Version Icon](<../../_media/notebook_version_d9039b_b68fae.png>) in the box for that Experiment Run.

The version of the notebook associated with the run appears in the main window with a highlight bar showing the date and time of the run.

### Add a tag to a run

Tags are key-value pairs that you can create and use later to [search for runs](#filter-runs).

1. In the **Details** table on the [run page](#run-details-screen), click **Add tags** next to **Tags**.

   ![Tag button on Details page](<../../_media/tags_open_f35860_627427.png>)
2. The Add/Edit tags dialog opens. In the **Key** field, enter a name for the key, and click **Add tag**.

   ![Add a tag.](<../../_media/tag_add_ad6d03_e7086d.png>)
3. In the **Value** field, enter the value for the tag.
4. Click the plus sign to save the key-value pair you just entered.

   ![Plus sign to save key-value pair.](<../../_media/save_tag_b69a2f_796892.png>)
5. To add additional tags, repeat steps 2 through 4.
6. When you are done, click **Save tags**.

### Edit or delete a tag for a run

1. In the **Details** table on the [run page](#run-details-screen), click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) next to the existing tags.

   ![tag table](<../../_media/existing_tags_open_7d4c5d_a9af4f.png>)
2. The Add/Edit tags dialog opens.

   1. To delete a tag, click the X on that tag.

      ![Delete a tag.](<../../_media/delete_tag_6752da_aaec0a.png>)
   2. To edit a tag, select the key from the drop-down menu, and edit the value in the **Value** field. Click the plus sign to save your change.

      ![Edit a tag.](<../../_media/edit_tag_e5ebee_65efc1.png>)
3. When you are done, click **Save tags**.

## Rename run

To rename a run, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) at the upper right corner of the run page (next to the **Permissions** button) and select **Rename**.

![Rename a run from the run page.](<../../_media/rename_run_8f3ec7_6db727.png>)

## Select columns to display

To control the columns displayed in the runs table on the experiment details page, click **Columns** and select from the drop-down menu.
