---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with data warehousing using Databricks SQL

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with Databricks SQL for data warehousing, from basic concepts to advanced usage with BI tools, dashboards, and SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you're a data analyst who works primarily with SQL queries and your favorite BI tools, Databricks SQL provides an intuitive environment for running ad-hoc queries and creating dashboards on data stored in your data lake.

Note

Databricks SQL Serverless is not available in Azure China. Databricks SQL is not available in Azure Government regions.

## Learn the basics

| Step | Description |
| --- | --- |
| [Basic Databricks SQL concepts](<concepts.md>) | Familiarize yourself with the core interfaces, query concepts, data management tools, and authentication model in Databricks SQL. |
| [Data warehousing architecture](<data_warehousing_concepts.md>) | Understand lakehouse architecture, medallion layers, and data modeling approaches for building a data warehouse. |

## Build your first assets

| Step | Description |
| --- | --- |
| [Explore sample dashboards](<sample_dashboards.md>) | Import and interact with dashboards from the Dashboard Samples Gallery that visualize queries on sample data. |
| [Create an AI/BI dashboard](<../16_Business_intelligence/create_dashboard/_index.md>) | Build a dashboard to explore data and share insights with your team using AI-assisted authoring and an enhanced visualization library. |
| [Create a SQL warehouse](<../18_Compute/create/_index.md>) | Provision a SQL warehouse to start running queries on your data. |

## Connect and automate

| Step | Description |
| --- | --- |
| [Use Databricks SQL with a notebook](<../20_Notebooks/notebook_compute.md#notebook-sql-warehouse>) | Attach a notebook to a SQL warehouse to run SQL alongside Python, Scala, or R. |
| [Load data with COPY INTO](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) | Use COPY INTO to ingest data from cloud object storage into your Databricks SQL tables. |
| [Use Databricks SQL in a job](<../07_Data_Engineering/sql.md>) | Create, schedule, and monitor workflows that include Databricks SQL queries, dashboards, and alerts. |
| [Connect BI tools with Partner Connect](<../24_Technology_partners/bi.md>) | Connect your Azure Databricks workspace to a BI and visualization partner solution. |
