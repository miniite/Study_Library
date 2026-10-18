---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/build_dashboards"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/build-dashboards"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build dashboards with MLflow metadata in system tables

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/build-dashboards)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build dashboards for experiments runs using system tables data
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/build-dashboards](https://learn.microsoft.com/en-us/azure/databricks/mlflow/build-dashboards); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Using MLflow metadata in [system tables](<../25_Administration/mlflow/_index.md>), you can build [dashboards](<../16_Business_intelligence/dashboards.md>) to analyze your MLflow experiments and runs from the entire workspace. Using the existing MLflow UI and REST APIs for these tasks would require extensive, time-consuming iteration.

## Dashboard for single run details

To start visualizing your MLflow data, download [this example dashboard](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/mlflow_system_tables_dashboard.lvdash.json) as a JSON file and [import it into your workspace](<../16_Business_intelligence/import_export.md#import>). This dashboard contains a skeleton of data to replicate what is shown on the run details page in the MLflow UI.

For a given experiment ID, run ID, and metric name, it displays run details along with tags, parameters, and a metric graph. You can obtain the experiment ID and run ID from the run details page, both from the UI and in the URL itself: `https://<workspace>.databricks.com/ml/experiments/<experiment_id>/runs/<run_id>`.

![run experiment ids](<../_media/run_experiment_ids_a95c6c_2318d5.png>)

If you navigate to the dashboard panel from the left navigation menu, you can import the dashboard from a JSON file definition [here](https://gist.github.com/ian-ack-db/684a83040a557f92f1668449c0df75df). From there, you can use the input boxes on the top to filter for the relevant run and experiment within your workspace to plot. Feel free to explore the queries and change the plots to meet your needs.

![run details dashboard](<../_media/dashboard_run_details_c8b358_850b78.png>)

![dashboard queries](<../_media/dashboard_queries_6b1727_2303db.png>)

## Dashboard to monitor average GPU utilization across experiments

On the fourth tab from the above dashboard, you can input a metric name to get summary statistics across all experiments with that metric within a given time window. This information can be useful for monitoring [system metrics](https://mlflow.org/docs/latest/ml/tracking/system-metrics/) recorded by MLflow across your workspace to monitor for inefficient CPU, memory, or GPU utilization.

![average GPU utilization dashboard](<../_media/dashboard_gpu_utilization_0445f7_08f2f4.png>)

In the example, we can see several experiments with an average GPU utilization of less than 10% which we may want to investigate.
