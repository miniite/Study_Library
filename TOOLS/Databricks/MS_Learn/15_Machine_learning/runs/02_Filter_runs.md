---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/runs/02_Filter_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View training results with MLflow runs - Filter runs

[← View run details](<01_View_run_details.md>) · [Download runs →](<03_Download_runs.md>) · section 2/6 of [View training results with MLflow runs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can search for runs in the table on the experiment details page based on parameter or metric values. You can also search for runs by tag.

- To search for runs that match an expression containing parameter and metric values, enter a query in the search field and press Enter. Some query syntax examples are:

  `metrics.r2 > 0.3`

  `params.elasticNetParam = 0.5`

  `params.elasticNetParam = 0.5 AND metrics.avg_areaUnderROC > 0.3`

  `MIN(metrics.rmse) <= 1`

  `MAX(metrics.memUsage) > 0.9`

  `LATEST(metrics.memUsage) = 0 AND MIN(metrics.rmse) <= 1`

  By default, metric values are filtered based on the last logged value. Using `MIN` or `MAX` lets you search for runs based on the minimum or maximum metric values, respectively. Only runs logged after August 2024 have minimum and maximum metric values.
- To search for runs by tag, enter tags in the format: `tags.<key>="<value>"`. String values must be enclosed in quotes as shown.

  `tags.estimator_name="RandomForestRegressor"`

  `tags.color="blue" AND tags.size=5`

  Both keys and values can contain spaces. If the key includes spaces, you must enclose it in backticks as shown.

  ```
  tags.`my custom tag` = "my value"
  ```

You can also filter runs based on their state (Active or Deleted), when the run was created, and what datasets were used. To do this, make your selections from the **Time created**, **State**, or **Datasets** drop-down menus respectively.

![Filter runs](<../../_media/quick_start_nb_experiment_2830b1_318904.png>)
