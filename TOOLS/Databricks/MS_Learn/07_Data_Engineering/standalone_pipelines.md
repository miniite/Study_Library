---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/standalone_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/standalone-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standalone pipelines vs. Lakeflow pipelines

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/standalone-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Standalone materialized views and streaming tables each run in a pipeline managed for you. A Lakeflow pipeline orchestrates many datasets. Compare the two.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/standalone-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/standalone-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks offers two ways to build materialized views and streaming tables: standalone pipelines, or Lakeflow pipelines. Both are built on Apache Spark™ Declarative Pipelines and produce Unity Catalog managed tables. The difference is how much of the pipeline you author and operate.

- A **standalone** materialized view or streaming table is a single dataset. Azure Databricks creates and manages a pipeline behind the scenes to refresh it. You create and refresh standalone datasets with SQL from a Databricks SQL warehouse, or from a notebook on serverless general compute with either `spark.sql()` or the Python pipelines decorators. See [Standalone materialized views and streaming tables](<../09_Data_warehousing/mv_st.md>).
- A **Lakeflow pipeline** is a pipeline that you author and operate as a unit. It can contain many datasets, in SQL and Python, with dependency orchestration, lineage, and pipeline-wide operational features. See [What are pipelines?](<pipelines.md>).

When you create a standalone materialized view or streaming table, the managed pipeline appears on the **Jobs & Pipelines** page with a pipeline type of `MV/ST`. Datasets defined in a Lakeflow pipeline have a pipeline type of `ETL`.

## When to use a standalone pipeline

Use standalone materialized views and streaming tables when:

- You accelerate queries or transform data with a single materialized view or streaming table.
- You work from a Databricks SQL warehouse, the SQL editor, or a notebook on serverless general compute, and schedule refreshes with `SCHEDULE`, `TRIGGER ON UPDATE`, or a SQL task in a job.
- You don't need sinks, multi-stage orchestration, or other pipeline-only features.

## When to use a Lakeflow pipeline

Use a Lakeflow pipeline when:

- You build a multi-stage pipeline with intermediate datasets, where Azure Databricks manages dependencies and lineage across the datasets. Intermediate datasets can be published to the catalog or kept private to the pipeline.
- You author tables and flows in Python.
- You write to external Delta tables or event streaming destinations using sinks (`create_sink()` or `foreach_batch_sink()`).
- You apply change data capture from a database snapshot using `create_auto_cdc_from_snapshot_flow()`.
- You want triggered or continuous execution across the whole pipeline.

## Comparison

| Property | Standalone streaming table or materialized view | Pipeline streaming table or materialized view |
| --- | --- | --- |
| Authoring interface | SQL syntax, from a Databricks SQL warehouse or with `spark.sql()` in a notebook on serverless general compute. In a notebook, you can also define the dataset in Python with the `@materialized_view` and `@table` decorators | SQL and Python |
| Scope | One dataset, in a pipeline that Azure Databricks manages for you | Many datasets in one pipeline, with dependency orchestration and lineage |
| Execution | Triggered, with `SCHEDULE`, `TRIGGER ON UPDATE`, or a SQL task | Triggered or continuous |
| Pipeline-only features |  | Sinks, `create_auto_cdc_from_snapshot_flow()`, private datasets |
| Pipeline type label | `MV/ST` | `ETL` |
| Move between pipelines | Not supported; recreate the table in the target pipeline | Supported |
