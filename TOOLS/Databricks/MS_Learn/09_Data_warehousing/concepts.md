---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL concepts

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn fundamental Databricks SQL concepts in data management, computation, and authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page introduces the core concepts you need to use Databricks SQL effectively.

## Interfaces and tools

| Interface | Description |
| --- | --- |
| [SQL editor](<queries.md>) | A browser-based interface for writing and running SQL queries. Includes integrated AI assistance, code comments, and version history. |
| [AI/BI](<../16_Business_intelligence/ai_bi.md>) | A business intelligence solution that includes dashboards and Genie Agents for self-service data analysis and conversational data exploration. |
| [Notebooks](<../20_Notebooks/notebook_compute.md#notebook-sql-warehouse>) | Interactive documents that combine SQL with Python, Scala, or R. Attach a notebook to a SQL warehouse to run SQL alongside other languages. |
| [Metric views](<../27_Unity_Catalog/metric_views.md>) | A semantic layer for defining reusable business metrics with consistent calculations across queries and dashboards. |
| [Alerts](<alerts.md>) | Automated monitors that evaluate query results against a condition and deliver notifications when the condition is met. |
| [Jobs](<../07_Data_Engineering/sql.md>) | Scheduled execution of SQL queries for automated data processing and reporting workflows. |
| [ETL](<mv_st.md>) | Define and refresh streaming tables and materialized views in Databricks SQL for incremental ETL pipelines. |
| [REST API](https://docs.databricks.com/api/workspace) | A programmatic interface for automating and managing Databricks SQL objects. |

## Queries and computation

| Concept | Description |
| --- | --- |
| [Query](<queries.md>) | A SQL statement that retrieves or transforms data. Queries in Databricks SQL are saved, versioned, and reusable. |
| [SQL warehouse](<../18_Compute/sql_warehouse.md>) | The compute resource that executes SQL queries. All Databricks SQL interfaces run queries on a SQL warehouse. |
| [Query history](<query_history.md>) | A record of executed queries including execution time, resource usage, and performance characteristics. |
| [Query profile](<query_profile/_index.md>) | A detailed view of a query's execution plan. Use it to identify bottlenecks and optimization opportunities. |
| [Visualization](<../06_Data_guides/visualizations.md>) | A graphical representation of query results, such as a bar chart, line chart, or table. |

## Data management

| Concept | Description |
| --- | --- |
| [Dashboard](<../16_Business_intelligence/dashboards.md>) | A collection of visualizations and commentary built from one or more queries. Dashboards are shareable and support interactive filtering. |
| [Metric view](<../27_Unity_Catalog/metric_views.md>) | A named, reusable definition of a business metric backed by a SQL expression. Enforces consistent calculations across teams and tools. |
| [Streaming table](<mv_st.md>) | A table that ingests data incrementally from a streaming source, managed by a standalone pipeline. |
| [Materialized view](<mv_st.md>) | A precomputed view whose results are stored and refreshed automatically by a standalone pipeline. |

## Authentication and authorization

| Concept | Description |
| --- | --- |
| User and group | A user is a unique individual with access to the Azure Databricks workspace. A group is a collection of users managed together for access control purposes. |
| [Personal access token](<../23_Developers/pat/_index.md>) | A credential used to authenticate to the REST API and to connect third-party tools to SQL warehouses. |
| [Access control list](<../26_Security_compliance/access_control/_index.md>) | A set of permissions attached to an object that controls which principals can perform which actions on it. |
| [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) | The governance layer for Azure Databricks. Provides centralized access control, auditing, lineage, and data discovery across workspaces. |
