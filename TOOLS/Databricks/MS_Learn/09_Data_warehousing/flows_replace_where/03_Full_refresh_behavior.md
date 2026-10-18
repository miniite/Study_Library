---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/flows_replace_where/03_Full_refresh_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# REPLACE WHERE flows for standalone streaming tables - Full refresh behavior

[← Backfill historical data](<02_Backfill_historical_data.md>) · [Incremental refresh →](<04_Incremental_refresh.md>) · section 3/5 of [REPLACE WHERE flows for standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use REPLACE WHERE flows to recompute and overwrite a specific subset of a standalone streaming table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A full refresh of a REPLACE WHERE flow re-executes the source query using only the flow's defined predicate. It permanently deletes every row in the target that doesn't match that predicate, including rows that predicate overrides or DML statements previously inserted outside the defined predicate range.

Warning

A full refresh clears all existing data and re-executes the flow using only its defined predicate. If a pipeline has been running for a year with a 7-day predicate, a full refresh results in the table containing only the last 7 days of data. All older rows are permanently deleted.

```sql
REFRESH STREAMING TABLE orders_enriched FULL;
```

To prevent full refreshes on a table, set the table property `pipelines.reset.allowed` to `false`:

```sql
CREATE OR REFRESH STREAMING TABLE orders_enriched
  TBLPROPERTIES (pipelines.reset.allowed = 'false')
  FLOW REPLACE WHERE date >= date_add(current_date(), -7) BY NAME
  ...
```
