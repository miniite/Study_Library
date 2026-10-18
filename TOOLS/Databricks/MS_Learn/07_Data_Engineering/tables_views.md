---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tables_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/tables-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tables and views in Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/tables-views)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare tables, views, materialized views, and streaming tables in Azure Databricks: how each stores and serves data, and when to use each one.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/tables-views](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/tables-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables, views, materialized views, and streaming tables are the core data objects for data engineering in Azure Databricks, each with different storage and refresh behavior.

## Table

A table is a structured dataset stored in a specific location. The default table type created in Azure Databricks is a Unity Catalog managed table. Tables can be queried and manipulated using SQL commands or DataFrame APIs, supporting operations like `INSERT`, `UPDATE`, `DELETE`, and `MERGE INTO`. See [Azure Databricks tables](<../21_Tables/tables.md>)

## View

A view is a virtual table defined by a query that does not store data and can present data from one or more tables in a specific format or abstraction. Views are useful for simplifying complex queries, encapsulating business logic, and providing a consistent interface to the underlying data without duplicating storage. See [What is a view?](<../06_Data_guides/views.md>)

## Materialized view

Similar to a view, a materialized view is defined by a query. However, unlike a view, a materialized view precomputes and stores the query's result. Queries can run faster against materialized view than views, but take up extra storage. You can use Databricks SQL to create and refresh a standalone materialized view or use Lakeflow pipelines to create and refresh one or more materialized views, streaming tables, and views. See [Use standalone materialized views](<../09_Data_warehousing/materialized/_index.md>) and [Materialized views](<materialized_views.md>).

## Streaming table

A streaming table is a type of Unity Catalog managed table that includes the processing logic using [flows](<flows.md>) to define it. You can use Databricks SQL to create and refresh a standalone streaming table or use Lakeflow pipelines to create and refresh one or more streaming tables, materialized views, and views. See [Use standalone streaming tables](<../09_Data_warehousing/streaming/_index.md>) and [Streaming tables](<streaming_tables.md>).

## Materialized view vs. streaming table

Materialized views and streaming tables are two common data objects used for data engineering. Materialized views use batch semantics and streaming tables use streaming semantics. For a comparison between batch and streaming, and considerations for choosing them for your data engineering workloads, see [Batch vs. streaming data processing in Azure Databricks](<batch_vs_streaming.md>).
