---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_apply_changes_into"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AUTO CDC INTO (pipelines)

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into)

<!-- explainer:start -->
> **From Microsoft Learn** - Read changes from a CDC source and apply them to a streaming table in Lakeflow pipelines SQL with the `AUTO CDC ... INTO` statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `AUTO CDC ... INTO` statement to create a flow that uses Lakeflow pipelines change data capture (CDC) functionality. This statement reads changes from a CDC source and applies them to a streaming target.

- To learn about CDC, see [Change data capture and snapshots](<../what_is_cdc/_index.md>).
- For more details about using `AUTO CDC`, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).
- For more detail about `CREATE FLOW`, see [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>).

## Sections (read in order)

1. [Syntax](<01_Syntax.md>)
2. [Parameters](<02_Parameters.md>)
3. [Notes](<03_Notes.md>)
