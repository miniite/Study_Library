---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_relationships/01_What_problem_do_relationships_solv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard relationships - What problem do relationships solve? + How do dashboard relationships work?

[← overview](<_index.md>) · [What data models are supported? →](<02_What_data_models_are_supported.md>) · section 1/4 of [Dashboard relationships](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Dashboard relationships build multi-fact semantic models scoped to an AI/BI dashboard by defining how datasets join, without pre-joining data in SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What problem do relationships solve?

Before relationships, an author who wanted to join metrics from multiple fact tables (for example, `orders.revenue` and `shipments.cost`), grouped by region, had to pre-join both fact tables to the region dimension and aggregate carefully to avoid fan-out, the row duplication that happens when a join multiplies rows instead of matching them one-to-one. That join logic lived in SQL, duplicated across every dataset that needed it.

With relationships, the author defines the join once. The query engine decides what to join at runtime, based on the fields in the visualization. There's no fan-out, double-counting, or duplicated SQL.

You define a relationship between two dashboard datasets by choosing a join field in each and setting the cardinality, such as many-to-one from a fact table to a dimension. The related datasets then form a traversable graph, and the query engine resolves the joins each visualization needs at query time, so filters and measures flow across connected datasets without pre-joining data in SQL.

A model can span several fact tables that meet at shared dimensions, and a dimension can snowflake out to further dimensions. Figure 1 shows a model with three fact tables joined through four shared dimensions, two of which snowflake one level further.

![Figure 1: Orders, Shipments, and Returns fact tables joined through shared dimensions (Date, Store, Product, Customer), with Store and Product snowflaked further to Geography, Category, and Department](<../../_media/dashboard_relationships_data_model_0cb32_04a6c4.png>)

*Figure 1. A dashboard relationship model spans multiple fact tables joined through shared dimensions, with some dimensions snowflaked one level further. Even a snowflaked dimension like Geography stays reachable from every connected fact table.*

To create relationships and cross-dataset measures, see [Create dashboard relationships](<../create_relationships.md>).
