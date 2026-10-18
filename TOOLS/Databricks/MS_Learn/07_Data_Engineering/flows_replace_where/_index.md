---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_where"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch processing with REPLACE WHERE flows

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where)

<!-- explainer:start -->
> **From Microsoft Learn** - Use REPLACE WHERE flows in Lakeflow pipelines to recompute and overwrite a specific subset of a table in a batch operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

REPLACE WHERE flows in Lakeflow pipelines recompute and overwrite a targeted subset of a table without reprocessing your entire table history. They handle late-arriving data, upstream reprocessing, schema evolution, and backfills.

With a REPLACE WHERE flow, you define a predicate on the target table. All rows matching the predicate are deleted and replaced by re-evaluating the source query for that same predicate range. Rows that don't match the predicate are left untouched.

## Sections (read in order)

1. [Requirements + Create a REPLACE WHERE flow](<01_Requirements_Create_a_REPLACE_WHER.md>)
2. [Backfill historical data](<02_Backfill_historical_data.md>)
3. [Incremental refresh](<03_Incremental_refresh.md>)
4. [Examples](<04_Examples.md>)
