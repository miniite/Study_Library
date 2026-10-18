---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/visualize_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/visualize-runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare MLflow runs and models using graphs and charts

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/visualize-runs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the visualizations that are available for comparing runs in the MLflow UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/visualize-runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/visualize-runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use the visualizations that are available for comparing runs in the MLflow UI. The chart view page shows a collection of charts comparing the runs of an experiment. You can customize this page by selecting runs to include, modifying charts, and creating new charts. With [MLflow 3](<mlflow_3_install/_index.md>), all of these features are available for models from the **Models** tab as well. For more details, see [Track and compare models using MLflow Logged Models](<logged_model/_index.md>).

MLflow metadata for experiments and runs is also available in system tables, where you can leverage [Databricks SQL](<../09_Data_warehousing/sql.md>) and all the lakehouse tooling Databricks offers to visualize your experiment data. See [MLflow system tables reference](<../25_Administration/mlflow/_index.md>) for further details.

To display the chart view page, click the **Chart view** icon on the experiment details page.

![Chart View button on experiment details page.](<../_media/chart_view_button_0ec11c_f7ed7d.png>)

For information about the runs list page, see [View training results with MLflow runs](<runs/_index.md>). To display runs from multiple experiments, see [Compare runs from multiple experiments](<runs/_index.md>).

## Chart overview

By default, charts on this page show the most recent 10 runs. As you roll your cursor over the lines on a chart, details for that run appear.

![Video showing that lines highlight and display details as you roll over them.](<../_media/chart_details_aa01f5_4452c8.gif>)

You can move or resize a chart, or enlarge it to full screen. A kebab menu at the upper-right of the chart lets you edit, delete, or download the chart.

![Chart controls including move, resize, and kebab menu.](<../_media/chart_controls_2ba92e_a0798b.png>)

## Select runs to display

To select the number of runs to display, click ![Show run icon](<../_media/show_run_icon_72c68a_6903ff.png>) at the top of the list of runs.

![Use the show-hide run menu to show the first 10, 20, or all runs.](<../_media/show_hide_run_menu_696191_9d725e.png>)

Runs that are shown on the charts are indicated by ![Show run icon](<../_media/show_run_icon_72c68a_6903ff.png>) and a colored dot. Runs not shown on the charts are indicated by ![Hide run icon](<../_media/hide_run_icon_912249_fa3b76.png>) and a grayed-out dot.

![Displayed and hidden runs.](<../_media/hidden_runs_9d24cb_027996.png>)

## Manage runs

To delete, compare, or add or remove tags from a run, check the box next to the left of the run(s). When one or more runs is checked, the **Delete**, **Compare**, and **Add tags** buttons appear.

![Select runs to delete, compare, or add/edit tags.](<../_media/manage_run_buttons_006723_0f83b0.png>)

For details about the comparing runs page, see [Compare runs](<runs/_index.md>).

## Filter runs

Use the search field to the right of the **Chart view** icon to filter runs based on parameter or metric values or by tag. For details, see [Filter runs](<runs/02_Filter_runs.md#filter-runs>).

## Sort runs

To change the sort order of runs shown in the charts, select the parameter to sort by from the **Sort** dropdown menu.

![Use the sort dropdown menu to sort runs by a parameter.](<../_media/sort_dropdown_ce1f95_b2564e.png>)

## Group runs

To group runs by parameter value, select one or more parameters from the **Group by** dropdown menu.

![Use the Group by dropdown menu to group runs by parameter value.](<../_media/groupby_dropdown_260763_78e6ae.png>)

## Create new visualizations

To add a chart, click **Add chart**, and select the type of chart to add from the dropdown menu.

![Add a new chart.](<../_media/add_chart_menu_bb3d3c_9222a5.png>)

### Parallel coordinates chart

A parallel coordinates plot is useful in understanding the effect of parameter settings on model performance and investigating relationships between parameters and metrics. To create a parallel coordinates plot, select **Parallel coordinates** from the menu. In the dialog, select the parameters and metrics to investigate.

![Dialog to set up parallel coordinates plot.](<../_media/parallel_coord_dialog_1efe64_138f7a.png>)

In this example, the runs highlighted in the black boxes suggest that lower values for `max_depth` result in higher values for the metric `auc`.

![Example parallel coordinates plot.](<../_media/parallel_coord_plot_89423f_49e7f4.png>)
