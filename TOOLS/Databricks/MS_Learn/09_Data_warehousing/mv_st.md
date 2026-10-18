---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/mv_st"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standalone materialized views and streaming tables

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/)

<!-- explainer:start -->
> **From Microsoft Learn** - Define standalone materialized views and streaming tables outside a pipeline with simple SQL, and refresh them from a SQL warehouse or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines are the most common way to build materialized views and streaming tables with Apache Spark™ Declarative Pipelines on Azure Databricks. You can also define standalone materialized views and streaming tables outside of a Lakeflow pipeline using simple query syntax, and Azure Databricks manages the underlying pipelines for you. Standalone tables can be created and refreshed from a Databricks SQL warehouse or from a notebook running on serverless general compute.

To decide between standalone tables and a Lakeflow pipeline, see [Standalone pipelines vs. Lakeflow pipelines](<../07_Data_Engineering/standalone_pipelines.md>). To build materialized views and streaming tables as part of a managed pipeline, see [Spark Declarative Pipelines on Lakeflow](<../07_Data_Engineering/ldp.md>).

Note

This section was previously called "Pipelines for Databricks SQL." It was renamed to "Standalone materialized views and streaming tables" to reflect new support for creating standalone materialized views and streaming tables from a notebook running on serverless general compute, in addition to a Databricks SQL warehouse.

The following topics cover standalone materialized views and streaming tables.

| Topic | Description |
| --- | --- |
| [Requirements for standalone pipelines](<compute.md>) | Learn about the compute options for standalone materialized views and streaming tables, including feature support and regional availability. |
| [Use standalone streaming tables](<streaming/_index.md>) | Create, refresh, configure, and monitor streaming tables. |
| [Use standalone materialized views](<materialized/_index.md>) | Create, refresh, and query materialized views. |
| [When to use REPLACE WHERE vs. materialized views](<replace_where_vs_materialized_views.md>) | Choose between REPLACE WHERE flows and materialized views for batch extract, transform, and load (ETL) workloads. |

To create and refresh standalone materialized views and streaming tables with Python from a notebook, see [Use Python with standalone pipelines](<using_python/_index.md>).

## Additional resources

- [ETL in Databricks SQL](<sql_etl_tutorial/_index.md>)
- [Databricks SQL language reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/)
- [Lakeflow pipelines SQL language reference](<../07_Data_Engineering/sql_ref.md>)
- [What are pipelines?](<../07_Data_Engineering/pipelines.md>)
- [Use `ALTER` statements with pipeline datasets](<../07_Data_Engineering/using_alter_sql.md>)
