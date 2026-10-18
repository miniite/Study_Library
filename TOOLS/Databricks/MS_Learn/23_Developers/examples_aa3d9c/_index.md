---
id: "TOOLS/Databricks/MS_Learn/23_Developers/examples_aa3d9c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration examples

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples)

<!-- explainer:start -->
> **From Microsoft Learn** - Find bundle configuration examples for common bundle use cases and features, including jobs and pipelines running on serverless.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides example configuration for Declarative Automation Bundles (formerly known as Databricks Asset Bundles) features and common bundle use cases.

Complete bundle examples, outlined in the following table, are available in the [bundle-examples GitHub repository](https://github.com/databricks/bundle-examples/tree/main/knowledge_base):

| Bundle name | Description |
| --- | --- |
| [app\_with\_database](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/app_with_database) | A bundle with a Databricks app backed by an OLTP Postgres database |
| [app\_with\_genie\_space](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/app_with_genie_space) | A bundle that defines a Databricks app that uses a Genie agent. |
| [dashboard\_nyc\_taxi](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/dashboard_nyc_taxi) | A bundle with an AI/BI dashboard and a job that captures a snapshot of the dashboard and emails it to a subscriber |
| [database\_with\_catalog](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/database_with_catalog) | A bundle that defines an OLTP database instance and a database catalog |
| [databricks\_app](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/databricks_app) | A bundle that defines a Databricks App |
| [development\_cluster](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/development_cluster) | A bundle that defines and uses a development (all-purpose) cluster |
| [genie\_space\_nyc\_taxi](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/genie_space_nyc_taxi) | A bundle that defines a Genie agent that answers questions about the `samples.nyctaxi.trips` table. |
| [job\_backfill\_data](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_backfill_data) | A bundle that defines a job that runs a SQL task with a date parameter for backfilling data. |
| [job\_conditional\_execution](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_conditional_execution) | A bundle that defines a job that uses conditional task execution based on data quality checks. |
| [job\_file\_arrival](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_file_arrival) | A bundle that defines a job that uses file arrival triggers to automatically process new files when they arrive in a Unity Catalog volume. |
| [job\_read\_secret](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_read_secret) | A bundle that defines a secret scope and a job with a task that reads from it |
| [job\_table\_update\_trigger](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_table_update_trigger) | A bundle that demonstrates a workflow when producers write to Unity Catalog tables, consumers can trigger on table updates instead of time‑based schedules. |
| [job\_with\_multiple\_wheels](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_with_multiple_wheels) | A bundle that defines and uses a job with multiple wheel dependencies |
| [job\_with\_run\_job\_tasks](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_with_run_job_tasks) | A bundle with multiple jobs with run job tasks |
| [job\_with\_sql\_notebook](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/job_with_sql_notebook) | A bundle with a job that uses a SQL notebook task |
| [metric\_view](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/metric_view) | A bundle that create a Unity Catalog metric view. Once registered, the metric view becomes available to analysts and BI tools across your workspace, queryable with the `MEASURE()` SQL function. |
| [pipeline\_with\_schema](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/pipeline_with_schema) | A bundle that defines a Unity Catalog schema and a pipeline that uses it |
| [private\_wheel\_packages](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/private_wheel_packages) | A bundle that uses a private wheel package from a job |
| [python\_wheel\_poetry](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/python_wheel_poetry) | A bundle that builds a `whl` with Poetry |
| [serverless\_job](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/serverless_job) | A bundle that uses serverless compute to run a job |
| [share\_files\_across\_bundles](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/share_files_across_bundles) | A bundle that includes files located outside the bundle root directory. |
| [spark\_jar\_task](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/spark_jar_task) | A bundle that defines and uses a Spark JAR task |
| [target\_includes](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/target_includes) | A bundle that demonstrates the concept of using target\_includes (or similar include mechanisms) to organize job configurations across different environments without duplication. |
| [vector\_search\_product\_discovery](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/vector_search_product_discovery) | A bundle that demonstrates semantic product search using [Databricks Vector Search](<../../13_Develop_agents/ai_search/_index.md>). |
| [write\_from\_job\_to\_volume](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/write_from_job_to_volume) | A bundle that writes a file to a Unity Catalog volume |

## Sections (read in order)

1. [Bundle scenarios](<01_Bundle_scenarios.md>)
2. [Dashboard configuration](<02_Dashboard_configuration.md>)
3. [Job configuration](<03_Job_configuration.md>)
4. [Pipeline configuration](<04_Pipeline_configuration.md>)
