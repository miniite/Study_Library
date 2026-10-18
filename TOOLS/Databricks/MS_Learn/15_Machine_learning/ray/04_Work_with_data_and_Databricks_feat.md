---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray/04_Work_with_data_and_Databricks_feat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ray on AI Runtime - Work with data and Databricks features

[← Use Ray with the Databricks CLI](<03_Use_Ray_with_the_Databricks_CLI.md>) · [Migrate an existing Ray workload →](<05_Migrate_an_existing_Ray_workload.md>) · section 4/5 of [Ray on AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Run Ray workloads on AI Runtime from notebooks or the CLI, with examples for training, batch inference, data processing, and tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ray workloads can access data in Unity Catalog volumes, record runs with MLflow, and run as Lakeflow Jobs tasks defined with Declarative Automation Bundles.

### Access data in Unity Catalog

For tabular data in a Unity Catalog table, use [`ray.data.read_databricks_tables()`](https://docs.ray.io/en/latest/data/api/doc/ray.data.read_databricks_tables.html) to read a table or run a SQL query through a Databricks SQL warehouse. Specify the warehouse ID, catalog, and schema because AI Runtime does not provide a local Spark session. You can use SQL to perform joins, aggregations, and filters before Ray processes the results.

For file-based and unstructured data, use a Unity Catalog volume. Ray workers can access files using their `/Volumes/<catalog>/<schema>/<volume>/...` paths. For example, Ray Data can read Parquet files with `ray.data.read_parquet()` and write results with `Dataset.write_parquet()`.

### Track and orchestrate workloads

Use MLflow to record parameters, metrics, and artifacts from a Ray workload. See [Experiment tracking and observability](<../tracking_observability/_index.md>).

To schedule the workload or compose it with CPU data-preparation tasks, use Lakeflow Jobs and Declarative Automation Bundles. See [Schedule GPU workloads and compose tasks](<../productionizing_training_workloads/_index.md>).
