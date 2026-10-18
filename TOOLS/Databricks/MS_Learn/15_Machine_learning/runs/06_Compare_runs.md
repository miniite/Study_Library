---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/runs/06_Compare_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View training results with MLflow runs - Compare runs

[← Restore runs](<05_Restore_runs.md>) · [overview ↑](<_index.md>) · section 6/6 of [View training results with MLflow runs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can compare runs from a single experiment or from multiple experiments. The **Comparing Runs** page presents information about the selected runs in tabular format. You can also create visualizations of run results and tables of run information, run parameters, and metrics. See [Compare MLflow runs and models using graphs and charts](<../visualize_runs.md>).

The **Parameters** and **Metrics** tables display the run parameters and metrics from all selected runs. The columns in these tables are identified by the **Run details** table immediately above. For simplicity, you can hide parameters and metrics that are identical in all selected runs by toggling ![Show diff only button](<../../_media/show_diff_only_3aab4b_d2a447.png>).

![compare runs page tables](<../../_media/mlflow_run_comparison_table_e65b4d_65b19b.png>)

### Compare runs from a single experiment

1. On the [experiment details page](<../experiments/_index.md>), select two or more runs by clicking in the checkbox to the left of the run, or select all runs by checking the box at the top of the column.
2. Click **Compare**. The Comparing `<N>` Runs screen appears.

### Compare runs from multiple experiments

1. On the [experiments page](<../experiments/_index.md>), select the experiments you want to compare by clicking in the box at the left of the experiment name.
2. Click **Compare (n)** (**n** is the number of experiments you selected). A screen appears showing all of the runs from the experiments you selected.
3. Select two or more runs by clicking in the checkbox to the left of the run, or select all runs by checking the box at the top of the column.
4. Click **Compare**. The Comparing `<N>` Runs screen appears.

### Compare runs using system tables

MLflow metadata for experiments and runs is also available in system tables, where you can leverage [Databricks SQL](<../../09_Data_warehousing/sql.md>) and all the lakehouse tooling Databricks offers to analyze your experiment data. For more details, see [MLflow system tables reference](<../../25_Administration/mlflow/_index.md>).

## Copy runs between workspaces

To import or export MLflow runs to or from your Databricks workspace, you can use the community-driven open source project [MLflow Export-Import](https://github.com/mlflow/mlflow-export-import#why-use-mlflow-export-import).
