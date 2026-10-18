---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a metric view - Prerequisites

[← overview](<_index.md>) · [Create a metric view →](<02_Create_a_metric_view.md>) · section 1/4 of [Create a metric view](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create metric views in Catalog Explorer using a visual editor for fields and measures, with no SQL or YAML required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you create a metric view, verify that you have the following permissions:

- [`SELECT`](<../privileges_reference/_index.md>) privileges on the [table-like asset](<../basic_modeling/_index.md>) or SQL query used as the source.
- [`CREATE TABLE`](<../privileges_reference/_index.md>) and [`USE SCHEMA`](<../privileges_reference/_index.md>) privileges in the schema where you want to create the metric view.
- [`USE CATALOG`](<../privileges_reference/_index.md>) privilege on the parent catalog.
- `CAN USE` permission on a SQL warehouse or other compute resource running Databricks Runtime 17.3 or above.

A metastore administrator or catalog owner can grant all of these privileges. A schema owner or user with `MANAGE` privilege can grant `USE SCHEMA` and `CREATE TABLE` privileges on the schema.

Note

Creating a metric view is supported on Databricks Runtime 16.4 and above. This page uses features that require Databricks Runtime 17.3 or above, so 17.3 is the minimum for the example. Individual YAML features can require a later runtime. For the minimum runtime for each feature, see [Metric view feature availability](<../feature_availability.md>).
