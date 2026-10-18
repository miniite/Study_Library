---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_materialized_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE MATERIALIZED VIEW (pipelines)

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a materialized view in a pipeline with the `CREATE MATERIALIZED VIEW` SQL statement. Each pipeline update recalculates its results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *[materialized view](<../materialized_views.md>)* is a view where precomputed results are available for query and can be updated to reflect changes in the input. materialized views are backed by a pipeline. Each time a materialized view is updated, query results are recalculated to reflect changes in upstream datasets. You can update materialized views manually or on a schedule.

To learn more about how to perform or schedule updates, see [Run a pipeline update](<../updates/_index.md>).

## Sections (read in order)

1. [Syntax + Parameters](<01_Syntax_Parameters.md>)
2. [Required permissions](<02_Required_permissions.md>)
3. [Limitations](<03_Limitations.md>)
4. [Examples](<04_Examples.md>)
