---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/forecasting/03_Run_the_experiment_and_monitor_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting with AutoML (classic compute) - Run the experiment and monitor the results

[← Advanced configurations](<02_Advanced_configurations.md>) · [Register and deploy a model →](<04_Register_and_deploy_a_model.md>) · section 3/4 of [Forecasting with AutoML (classic compute)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use AutoML to automatically finding the best forecasting algorithm and hyperparameter configuration to predict values based on time-series data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To start the AutoML experiment, click **Start AutoML**. The experiment starts to run, and the AutoML training page appears. To refresh the runs table, click ![Refresh button](<../../_media/automl_refresh_button_6069c4_52b837.png>).

### View experiment progress

From this page, you can:

- Stop the experiment at any time.
- Open the data exploration notebook.
- Monitor runs.
- Navigate to the run page for any run.

With Databricks Runtime 10.1 ML and above, AutoML displays warnings for potential issues with the dataset, such as unsupported column types or high cardinality columns.

Note

Databricks does its best to indicate potential errors or issues. However, this may not be comprehensive and may not capture the issues or errors you may be searching for.

To see any warnings for the dataset, click the **Warnings** tab on the training page or the experiment page after the experiment completes.

![AutoML warnings](<../../_media/automl_alerts_8bdaf7_c94458.png>)

### View results

When the experiment completes, you can:

- [Register and deploy](#register-deploy-automl-ui) one of the models with MLflow.
- Select **View notebook for best model** to review and edit the notebook that created the best model.
- Select **View data exploration notebook** to open the data exploration notebook.
- Search, filter, and sort the runs in the runs table.
- See details for any run:
  - The generated notebook containing source code for a trial run can be found by clicking into the MLflow run. The notebook is saved in the **Artifacts** section of the run page. You can download this notebook and import it into the workspace, if downloading artifacts is enabled by your workspace administrators.
  - To view the run results, click in the **Models** column or the **Start Time** column. The run page appears, showing information about the trial run (such as parameters, metrics, and tags) and artifacts created by the run, including the model. This page also includes code snippets that you can use to make predictions with the model.

To return to this AutoML experiment later, find it in the table on the [Experiments page](<../experiments/_index.md>). The results of each AutoML experiment, including the data exploration and training notebooks, are stored in a `databricks_automl` folder in the [home folder](<../../05_Workspace_UI/workspace_browser.md#home-folder>) of the user who ran the experiment.
