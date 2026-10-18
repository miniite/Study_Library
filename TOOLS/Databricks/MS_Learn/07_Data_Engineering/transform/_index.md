---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/transform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/transform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data with pipelines

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/transform)

<!-- explainer:start -->
> **From Microsoft Learn** - Declare transformations in Lakeflow pipelines with Apache Spark operations, UDFs, and MLflow models, including stream-static joins and incremental aggregations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/transform](https://learn.microsoft.com/en-us/azure/databricks/ldp/transform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You declare transformations in pipelines to specify how records are processed through query logic, using common patterns like stream-static joins, incremental aggregations, and mixing streaming tables and materialized views.

You can define a dataset against any query that returns a DataFrame. You can use Apache Spark built-in operations, UDFs, custom logic, and MLflow models as transformations in your pipeline. After data has been ingested into your pipeline, you can define new datasets against upstream sources to create new streaming tables, materialized views, and views.

For guidance on choosing between views, materialized views, and streaming tables, see [What are pipelines?](<../pipelines.md>). To learn how to effectively perform stateful processing in a pipeline, see [Optimize stateful processing with watermarks](<../stateful_processing/_index.md>).

## Sections (read in order)

1. [Exclude tables from the target schema + Combine streaming tables and materialized views in a single pipeline](<01_Exclude_tables_from_the_target_sch.md>)
2. [Stream-static joins](<02_Stream_static_joins.md>)
3. [Use MLflow models in pipelines](<03_Use_MLflow_models_in_pipelines.md>)
4. [Retain manual deletes or updates](<04_Retain_manual_deletes_or_updates.md>)
