---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_datasets/02_MLflow_evaluation_dataset_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluation dataset reference - MLflow evaluation dataset UI

[← Evaluation dataset schema](<01_Evaluation_dataset_schema.md>) · [MLflow evaluation dataset SDK reference →](<03_MLflow_evaluation_dataset_SDK_refe.md>) · section 2/3 of [Evaluation dataset reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Evaluation datasets in MLflow store test inputs and ground-truth expectations for GenAI evaluation, with a defined schema and built-in lineage tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Datasets** tab in the MLflow experiment page provides a visual interface for managing your evaluation datasets and their records. The page uses a split-pane layout: the left pane lists all evaluation datasets associated with the experiment, and the right pane shows the records for the selected dataset. You can search, sort, create, edit, and delete datasets and records directly from the UI without writing any code.

![Evaluation datasets tab](<../../_media/evaluation_datasets_tab_8f2d9c_7329f3.png>)

From the right pane, you can edit record inputs and expectations inline, add tags to individual records, view the source trace for records created from production traces, and get a ready-to-use Python code snippet for running an evaluation against the dataset.

### Evaluation dataset UI overview

1. In the sidebar, click **Experiments** and open your experiment.
2. Click the **Datasets** tab. The left pane shows all evaluation datasets for this experiment. By default, datasets are sorted by last updated time. Use the search bar to filter by dataset name.
3. Click a dataset name to view its records in the right pane. You might need to scroll right and left to view all columns.
4. To enlarge the right pane, hover over the pane separator and click the left-pointing arrow. Click the arrow again to return to the default view.

   
5. To select the columns that appear, click the **Columns** button. Select or deselect the checkboxes. When you're done, click anywhere off the drop-down menu.

   

### Create an evaluation dataset

1. On the **Datasets** tab, click **Create dataset**.

   ![Create dataset button](<../../_media/create_dataset_a8493f_7fceb5.png>)
2. In the dialog, click **Select schema** to choose a Unity Catalog schema where you have `CREATE TABLE` permissions.
3. Enter a table name for the dataset. A preview of the full dataset name (`catalog.schema.table_name`) appears below the input.
4. Click **Create Dataset**.

### Add dataset records

To add existing traces to an evaluation dataset, see [Create a dataset using the UI](<../build_eval_dataset/02_Create_a_dataset_using_the_UI.md#create-a-dataset-using-the-ui>).

### Edit dataset records

The video shows the following steps:

1. Select a dataset in the left pane to view its records.
2. You can edit the **Inputs** and **Expectations** fields directly in the table. These fields accept JSON and validate your input as you type.
3. To add a new row, click **Add record**. A new row with default values appears at the top of the table.
4. To save all pending edits, click **Save changes** at the upper right.



### Delete records or datasets

- To delete records, use the checkboxes to select one or more records, then click **Delete (N)**.

![Delete record.](<../../_media/delete_record_f0ebde_5a6525.png>)

- To delete a dataset, click **Show details** to open the details pane, then click **Delete dataset** at the bottom of the pane. You can also delete a dataset from the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the dataset list.

![Evaluation dataset show details pane.](<../../_media/show_details_pane_e6de6b_2ba7b5.png>)

### View dataset details

To view metadata for the dataset, click **Show details** at the upper right. A pane opens, including the dataset name, ID, creation time, last update, source, and a link to view the dataset in Unity Catalog.

### Add and delete tags

In the **Tags** column, click a tag to edit it, or click **Add tags** to add a new tag.



### View source trace

In the **Source** column, click the trace to open an interactive window showing the full trace and assessments.



### Run an evaluation using the dataset

To open a dialog with a Python code template that loads the dataset and runs `mlflow.genai.evaluate()` with a default set of scorers:

1. Click **Run an evaluation**.

   ![Run evaluation button.](<../../_media/run_evaluation_button_1480b4_cc60c8.png>)
2. Click the copy icon, shown in the following image, to copy the snippet to your clipboard.

   ![Copy code snippet.](<../../_media/copy_run_eval_code_9df835_652126.png>)
