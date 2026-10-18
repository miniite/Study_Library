---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metric_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog metric views

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/)

<!-- explainer:start -->
> **From Microsoft Learn** - Define business metrics once in Unity Catalog metric views by separating measures from dimensions, then govern and query them across BI, SQL, and AI tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views are the core implementation of [Unity Catalog semantics](<uc_semantics.md>) in Unity Catalog. They provide a centralized way to define and manage business metrics by separating measure definitions from the fields (also called dimensions) used to group, filter, and aggregate them, so you can define metrics once and query them at runtime.

Standard views lock in aggregations and groupings at creation time. With a metric view, you define the metric once, for example *sum of revenue divided by distinct customer count*, and users can group by any available field. The query engine generates the correct computation.

![Diagram showing that metric views are defined on source tables, views, and queries and consumed from code and no code interfaces.](<../_media/what_is_b4e82e_ee824e.png>)

## Get started

Use the following pages to create, query, and manage metric views.

| Page | Description |
| --- | --- |
| [Create a metric view](<create/_index.md>) | Define metric views using SQL DDL or the Catalog Explorer UI, with built-in YAML validation. |
| [Query metric views](<query.md>) | Query metric views from SQL editors, notebooks, dashboards, Genie Agents, and alerts. |
| [Use metric views with external BI tools](<bi_tools.md>) | Query metric views from Power BI, Tableau, Sigma, and other external BI tools. |
| [Manage metric views](<manage.md>) | Control access, enable collaborative editing, and manage the metric view lifecycle. |
| [Tutorial: build a metric view with joins and data modeling](<tpch_example/_index.md>) | Walk through a complete sales analytics metric view with joins, measures, and agent metadata. |

## Core features

Use the following pages to learn about modeling, materialization, and agent metadata.

| Page | Description |
| --- | --- |
| [Model metric views](<basic_modeling/_index.md>) | Define sources, fields, measures, and filters. Model relationships using star and snowflake schemas with multi-level joins. |
| [Advanced techniques for metric views](<advanced_techniques/_index.md>) | Build complex metrics using composability and window measures for trailing averages, period-over-period changes, and cumulative totals. |
| [Use parameters with metric views](<use_parameters.md>) | Bind values at query time with parameters to serve many query variants from a single metric view. |
| [Materialization for metric views](<materialization/_index.md>) | Pre-compute and incrementally refresh aggregations. The query engine automatically rewrites queries to use materialized views when appropriate. |
| [Agent metadata in metric views](<agent_metadata/_index.md>) | Add synonyms, display names, and formatting rules to improve agent accuracy and display consistent formats across tools. |
| [Metric view YAML syntax reference](<yaml_reference/_index.md>) | Complete reference for the metric view YAML specification, including all fields, types, and formatting examples. |
