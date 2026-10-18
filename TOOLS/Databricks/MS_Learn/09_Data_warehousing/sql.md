---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data warehousing on Azure Databricks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about building a data warehousing solution on the Azure Databricks platform using Databricks SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/](https://learn.microsoft.com/en-us/azure/databricks/sql/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks SQL is a cloud data warehouse built on lakehouse architecture. It runs directly on your data lake, supports ANSI SQL with Delta Lake extensions, and provides the tools to build highly performant, cost-effective data warehouses without moving your data.

## Interfaces and tools

Databricks SQL runs on [SQL warehouses](<../18_Compute/sql_warehouse.md>) and is accessible from multiple interfaces for querying, visualization, pipeline management, and automation.

| Interface | Description |
| --- | --- |
| [SQL editor](<sql_editor.md>) | Write and run SQL queries with integrated AI assistance, code comments, and version history. |
| [Notebooks](<../20_Notebooks/notebook_compute.md#notebook-sql-warehouse>) | Attach a notebook to a SQL warehouse to run SQL alongside Python, Scala, or R. See [Notebooks and SQL warehouses](<../20_Notebooks/notebook_compute.md#notebook-sql-warehouse>) for limitations. |
| [Jobs](<../07_Data_Engineering/sql.md>) | Schedule SQL queries as jobs for automated data processing and reporting workflows. |
| [Dashboards](<../16_Business_intelligence/dashboards.md>) | Create interactive AI/BI dashboards with AI-assisted authoring to share insights across your organization. |
| [Metric views](<../27_Unity_Catalog/metric_views.md>) | Define business metrics with consistent calculations using a semantic layer. Reuse metrics across queries and dashboards. |
| [Alerts](<alerts.md>) | Monitor query results, evaluate conditions, and deliver notifications automatically. |
| [ETL](<mv_st.md>) | Define and refresh streaming tables and materialized views directly in Databricks SQL for incremental ETL pipelines. |
| [REST API](https://docs.databricks.com/api/workspace) | Automate and manage Databricks SQL objects programmatically. |

## Monitor and optimize

| Resource | Description |
| --- | --- |
| [Query history](<query_history.md>) | Review past query runs, execution times, and resource usage across your warehouse. |
| [Query profile](<query_profile/_index.md>) | Inspect the execution plan for a query to identify bottlenecks and optimization opportunities. |
| [Query performance insights](<performance_insights/_index.md>) | Get automatic insights and recommendations when queries run inefficiently. |

## Get started

If you're new to Databricks SQL, start with the concepts and then follow a hands-on walkthrough.

| Resource | Description |
| --- | --- |
| [Databricks SQL concepts](<concepts.md>) | Learn core concepts including queries, SQL warehouses, dashboards, and data management. |
| [Data warehousing architecture](<data_warehousing_concepts.md>) | Understand lakehouse architecture, medallion layers, and data modeling approaches for Databricks SQL. |
| [Get started with data warehousing](<get_started.md>) | Follow a complete walkthrough covering sample dashboards, notebooks, jobs, data ingestion, and SQL warehouse setup. |
| [Unity Catalog metric views](<../27_Unity_Catalog/metric_views.md>) | Define consistent, reusable business metrics with a semantic layer for use across queries and dashboards. |
| [Create an AI/BI dashboard](<../16_Business_intelligence/create_dashboard/_index.md>) | Build and publish your first dashboard with datasets, visualizations, and filters using AI-assisted authoring. |

## Reference

- [SQL language reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/)
- [Connect to a SQL warehouse](<../18_Compute/sql_warehouse.md>)
- [Databricks SQL release notes](https://learn.microsoft.com/en-us/azure/databricks/sql/release-notes/)
