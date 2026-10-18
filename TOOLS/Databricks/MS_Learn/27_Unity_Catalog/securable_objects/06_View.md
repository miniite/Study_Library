---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/06_View"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - View

[← Table](<05_Table.md>) · [Volume →](<07_Volume.md>) · section 6/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **view** is a read-only object defined by a stored SQL query over one or more tables or other views. Views recompute results on every query.

The following table summarizes important details about views:

| Detail | Description |
| --- | --- |
| Usage privileges | To access a view, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to `SELECT` on the view. The user doesn't need privileges on the underlying tables that the view queries. The view owner's privileges are used to resolve the underlying tables at query time. For table owners, this makes views useful for restricting access to specific rows or columns without exposing the underlying tables directly. |
| Inheritance | `SELECT` granted at the schema or catalog level applies to all current and future views in that schema or catalog. See [Privilege inheritance](<../permissions_concepts/_index.md>). |

For more information about views, see [What is a view?](<../../06_Data_guides/views.md>).

### Materialized view

A **materialized view** is a view that pre-computes and stores its query results. Results reflect the state of data at the time the materialized view was last refreshed.

The permissions model for materialized views is the same as that of standard views. In addition to `SELECT` and `MANAGE`, materialized views support the `REFRESH` privilege, which allows a user to trigger a refresh of the materialized view's results. Users with only `SELECT` and the appropriate [usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>) can query the stored results but cannot trigger a refresh.

For more information about materialized views, see [Materialized views](<../../07_Data_Engineering/materialized_views.md>).

### Metric view

A **metric view** is a read-only object that defines a set of reusable metric definitions based on one or more tables, views, or SQL queries. Users query a metric view as they would a standard view.

The permissions model for materialized views is the same as that of standard views. Users need `SELECT` and the appropriate [usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>) to query the metric view. The metric view owner's privileges are used to resolve the underlying data sources at query time.

For more information about metric views, see [Unity Catalog metric views](<../metric_views.md>).
