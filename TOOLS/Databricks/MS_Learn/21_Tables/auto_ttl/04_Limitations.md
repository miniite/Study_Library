---
id: "TOOLS/Databricks/MS_Learn/21_Tables/auto_ttl/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic row deletion with auto time-to-live - Limitations

[← Monitor auto time-to-live](<03_Monitor_auto_time_to_live.md>) · [overview ↑](<_index.md>) · section 4/4 of [Automatic row deletion with auto time-to-live](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use auto time-to-live to automatically delete rows from Unity Catalog managed tables after a configurable time period.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply to automatic time-to-live:

Important

Exact deletion timing is not guaranteed and may vary based on system load. For information on how to verify that data has been deleted, see [System tables](#system-tbls).

- Auto time-to-live is not supported on materialized views.
- `ALTER TABLE` and `ALTER STREAMING TABLE` syntax are not supported for modifying auto time-to-live on streaming tables. To add or change an auto time-to-live policy on an existing streaming table, update the `auto_ttl` parameter in the pipeline code and republish the pipeline.
- Column renaming is not supported for time columns that are defined in an auto time-to-live policy. If column mapping is turned on, this limitation still applies. See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).
- In rare cases, auto time-to-live operations may cause transaction conflicts. To reduce the risk of transaction conflicts, use liquid clustering, which reduces conflicts with row-level concurrency. See [Use liquid clustering for tables](<../clustering/_index.md>).

- If serverless compute can't access ADLS because of private link, auto time-to-live operations might fail. See [Private link error message](<../predictive_optimization/_index.md>)
