---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE FLOW (pipelines)

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a flow or backfill for a streaming table in Lakeflow pipelines SQL with the `CREATE FLOW` statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `CREATE FLOW` statement to create flows or backfills for tables in a pipeline.

Note

`CREATE FLOW` targeting a streaming table supports both `AUTO CDC ... INTO` and `REPLACE WHERE` flows. A managed table created with `CREATE TABLE ... FLOW` doesn't support change data capture: an `AUTO CDC ... INTO` flow against a managed table fails with `MANAGED_TABLE_DOES_NOT_SUPPORT_CDC`. `CREATE FLOW` into a streaming table isn't subject to that limitation. See [CREATE TABLE ... FLOW (pipelines)](<../ldp_sql_ref_create_table_flow.md>).

## Sections (read in order)

1. [Syntax + Parameters](<01_Syntax_Parameters.md>)
2. [Examples](<02_Examples.md>)
