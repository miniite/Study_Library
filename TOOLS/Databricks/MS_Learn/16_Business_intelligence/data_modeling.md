---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/data_modeling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data modeling in AI/BI dashboards

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/)

<!-- explainer:start -->
> **From Microsoft Learn** - Shape and reuse data in AI/BI dashboards using SQL datasets, custom calculations, local metric views, and dashboard relationships, and when to use each.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every AI/BI dashboard visualization reads from one or more datasets. On top of datasets, AI/BI dashboards give you several ways to shape and reuse your data without duplicating logic across datasets. Each option fits a different need, from lightweight per-dataset calculations to multi-fact semantic models, so you can choose the one that matches your analysis.

You can define modeling logic directly in a dashboard when it doesn't yet belong in the governed Unity Catalog layer, then promote it to Unity Catalog when it's ready for broader use. For metrics that must be governed and shared across dashboards, Genie Agents, or other tools, use Unity Catalog metric views. See [Unity Catalog metric views](<../27_Unity_Catalog/metric_views.md>).

## Datasets

Datasets are the queries or tables that supply data to a dashboard. Every other modeling option builds on top of a dataset. See [Create and manage dashboard datasets](<datasets/_index.md>).

## SQL datasets

A SQL dataset is defined by a query you write against any data source. Custom calculations build on a SQL dataset, adding new measures and fields (previously called dimensions) computed from it without changing the source SQL. They're useful for one-off calculations on top of a single SQL dataset, such as a profit margin measure or a categorized field. See [Add a SQL dataset](<datasets/_index.md>) and [What are custom calculations?](<custom_calculations/_index.md>).

## Local metric views

Local metric views let you define fields, measures, and join relationships in the dashboard using a visual interface, while keeping the semantic logic contained within a single dashboard. They retain the benefits of semantic objects, such as accurate aggregations regardless of grouping, and you can promote them to Unity Catalog when your metrics are ready for broader use. See [Local metric views](<local_metric_views.md>).

## Dashboard relationships

Dashboard relationships let you define a semantic model that spans multiple fact and dimension tables by specifying how datasets relate to one another. The query engine resolves joins at runtime, so you can slice fields and measures across any connected dataset and build multi-fact, multi-grain analysis in a single dashboard. Dashboard relationships are in Public Preview. See [Dashboard relationships](<dashboard_relationships/_index.md>).

## Choose the right approach

The dashboard-scoped modeling options solve different problems. Use the following table to decide which one fits your analysis.

| Approach | What it provides | Best fit |
| --- | --- | --- |
| SQL datasets | A SQL query against any data source, with optional custom calculations that add measures and fields without changing the source SQL | Lightweight, query-based analysis with per-dataset metrics |
| Local metric views | Fields, measures, and joins defined in the dashboard at a fixed grain, promotable to Unity Catalog | Reusable semantic logic that you might later promote to a governed Unity Catalog metric view |
| Dashboard relationships | A traversable join graph across multiple datasets, with reusable cross-dataset measures | Multi-fact, multi-grain analysis that spans several datasets in one dashboard |

For semantic logic that you plan to reuse across visualizations or refine over time, Databricks recommends local metric views rather than custom calculations on a SQL dataset. Local metric views define measures, fields, and joins once and can be promoted to Unity Catalog when the logic is ready for broader use. Reserve custom calculations for lightweight metrics scoped to a single SQL dataset.

For how metric views and dashboard relationships differ in grain, and when to choose between them, see [How do dashboard relationships compare to metric views?](<dashboard_relationships/_index.md>).

### Dashboard-scoped modeling compared to Unity Catalog

Local metric views and dashboard relationships are scoped to a single dashboard and do not create a Unity Catalog object. Use dashboard-scoped modeling for prototyping, dashboard-specific analysis, or when you want to iterate before promoting logic to Unity Catalog.

Use Unity Catalog metric views when metrics must be governed, queryable directly with SQL from any SQL client, and reusable across dashboards, Genie Agents, and other tools. When a local metric view is ready for broader use, you can **promote** it to Unity Catalog for global use. See [Export to a Unity Catalog metric view](<local_metric_views.md#export-to-uc>) and [Unity Catalog metric views](<../27_Unity_Catalog/metric_views.md>).

To speed up a published dashboard by pre-computing and storing dataset results, use dataset materialization. See [Dataset materialization in AI/BI dashboards](<materialization/_index.md>).

## In this section

| Page | Description |
| --- | --- |
| [Datasets](<datasets/_index.md>) | Create and manage the datasets that supply data to a dashboard. |
| [Local metric views](<local_metric_views.md>) | Define fields, measures, and joins in the dashboard, then promote them to Unity Catalog. |
| [Dashboard relationships](<dashboard_relationships/_index.md>) | Model joins across multiple datasets to build multi-fact semantic models. |
| [Custom calculations](<custom_calculations/_index.md>) | Add one-off measures and fields to a single SQL dataset, without changing its query. |
