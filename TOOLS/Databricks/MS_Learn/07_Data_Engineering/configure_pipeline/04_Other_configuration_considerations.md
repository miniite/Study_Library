---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_pipeline/04_Other_configuration_considerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure pipelines - Other configuration considerations

[← Set the run-as user](<03_Set_the_run_as_user.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Configure Lakeflow pipelines in the workspace UI: source code, target catalog and schema, compute, run-as identity, product edition, and pipeline mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following configuration options are also available for pipelines:

- The **Advanced** product edition gives you access to all pipeline features. You can optionally run pipelines using the **Pro** or **Core** product editions. See [Choose a product edition](#editions).
- Set the **Pipeline mode** to control how the pipeline processes data. See [Set the pipeline mode](#pipeline-mode).
- To run a pipeline continuously in production, Databricks recommends wrapping it in a continuous job rather than using the pipeline's built-in **Continuous** mode. See [Run a continuous pipeline with a continuous job](<../pipeline_mode.md#continuous-with-jobs>).
- If your workspace is not configured for Unity Catalog or your workload needs to use legacy Hive metastore, see [Use Lakeflow pipelines with legacy Hive metastore](<../hive_metastore.md>).
- Add **Notifications** for email updates based on success or failure conditions. See [Add email notifications for pipeline events](<../monitoring_ui/_index.md>).
- Use the **Parameters** field to declare key-value pairs that your SQL source code can reference with the [named parameter](<../../09_Data_warehousing/query_parameters.md>) syntax, and that can be overridden when starting an update or from a job. See [Use parameters with pipelines](<../parameters/_index.md>).
- Use the **Configuration** field to set Spark configuration values that control pipeline behavior, such as `pipelines.enzyme.enabled`. See [Pipeline properties reference](<../properties/_index.md>). For Python pipelines that need parameterization, the Configuration field also exposes values to `spark.conf.get()`. See [Reference parameters using the configuration field](<../parameters/_index.md>).
- Configure **Tags**. Tags are key-value pairs for the pipeline that are visible in the [Jobs & Pipelines list](<../monitoring_ui/_index.md>). Pipeline tags are not associated with billing.
- Use the **Preview** channel to test your pipeline against pending pipeline runtime changes and trial new features.

### Set the pipeline mode

The **Pipeline mode** setting controls how a pipeline processes data:

- **Triggered** is the default. The pipeline refreshes all tables with the data available when the update starts and then stops, so compute runs only for the duration of the update. Run triggered pipelines on demand or on a schedule. See [Pipeline task for jobs](<../pipeline/_index.md>).
- **Continuous** keeps tables fresh by processing new data as it arrives in the sources. This reduces the delay between new data and updated results, at the cost of an always-running cluster. Choose continuous mode only when you have a proven low-latency requirement.

To set the mode, use the **Pipeline mode** option in the pipeline settings when you create or edit a pipeline. For a full comparison of the two modes and guidance on choosing between them, see [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>).

### How configuration changes take effect

When you edit and save a pipeline's settings, the change applies to the next pipeline update. When a [continuous job](<../continuous.md>) orchestrates the pipeline, you don't need to restart the job for the updated settings to take effect; the job applies them on the next update. The job's schedule determines the execution mode, not the pipeline's **Pipeline mode** setting. See [Run a continuous pipeline with a continuous job](<../pipeline_mode.md#continuous-with-jobs>).

If you use the pipeline's built-in **Pipeline mode** setting instead of a continuous job:

- **Continuous pipelines** automatically restart with the updated configuration. This can interrupt an active update.
- **Changing the type** from triggered to continuous automatically starts a new update with the updated settings. Conversely, changing the type from continuous to triggered cancels an active update.

### Choose a product edition

Select the product edition with the best features for your pipeline requirements. The following product editions are available:

- `Core` to run streaming ingest workloads. Select the `Core` edition if your pipeline doesn't require advanced features such as change data capture (CDC) or expectations.
- `Pro` to run streaming ingest and CDC workloads. The `Pro` product edition supports all of the `Core` features, plus support for workloads that require updating tables based on changes in source data.
- `Advanced` to run streaming ingest workloads, CDC workloads, and workloads that require expectations. The `Advanced` product edition supports the features of the `Core` and `Pro` editions and includes data quality constraints with expectations.

You can select the product edition when you create or edit a pipeline. You can choose a different edition for each pipeline. For details, including a more comprehensive feature breakdown by edition, see the [Apache Spark™ Declarative Pipelines on Databricks product page](https://www.databricks.com/product/pricing/lakeflow-spark-declarative-pipelines).

Note

Serverless pipelines require the `Advanced` edition. Classic compute supports all editions.

Pipelines retain 60 days of past updates in the pipeline UI and the [Pipelines API](https://docs.databricks.com/api/workspace/pipelines).

Active (non-terminal) updates always appear. If an update is older than the retention window, Azure Databricks excludes it from list responses but keeps it in the underlying event log.

Note: If your pipeline includes features not supported by the selected product edition, such as expectations, you receive an error message explaining the reason for the error. You can then edit the pipeline to select the appropriate edition.

## Configure source code

You can use the asset browser in the Lakeflow Pipelines Editor to configure the source code defining your pipeline. Pipeline source code is defined in SQL or Python scripts stored in workspace files. When you create or edit your pipeline, you can add one or more files. By default, pipeline source code is located in the `transformations` folder in your pipeline's root folder.

Because pipelines automatically analyze dataset dependencies to construct the processing graph, you can add source code assets in any order.

For more details on using the Lakeflow Pipelines Editor, see [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>).

## Manage external dependencies for pipelines that use Python

Pipelines support using external dependencies in your pipelines, such as Python packages and libraries. To learn about options and recommendations for using dependencies, see [Manage Python dependencies for pipelines](<../external_dependencies.md>).

## Use Python modules stored in your Azure Databricks workspace

In addition to implementing your Python code in pipeline source code files, you can use Databricks Git Folders or workspace files to store your code as Python modules. Storing your code as Python modules is especially useful when you have common functionality you want to use in multiple pipelines or notebooks in the same pipeline. To learn how to use Python modules with your pipelines, see [Import Python modules from Git folders or workspace files](<../import_workspace_files.md>).
