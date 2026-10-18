---
id: "TOOLS/Databricks/MS_Learn/21_Tables/auto_ttl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic row deletion with auto time-to-live

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl)

<!-- explainer:start -->
> **From Microsoft Learn** - Use auto time-to-live to automatically delete rows from Unity Catalog managed tables after a configurable time period.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Auto time-to-live (Auto-TTL) automatically deletes rows from Unity Catalog managed tables after a configurable time period based on the value in a timestamp column. You define an expiration period in days and specify a timestamp column for comparison. Databricks runs `DELETE`, `PURGE`, and `VACUUM` operations in the background to remove expired rows and clear them from storage.

The following are two examples for how to use auto time-to-live:

- You might want to remove data older than 1 year to keep storage costs low. Expire rows 1 year after creation by specifying a 365 day expiration period on a `created_at` timestamp column.
- You might want to remove data that has been marked for deletion by another business process. Expire rows 20 days after a delete request is processed by specifying a 20 day expiration period on a custom `del_request_approved` timestamp column.

Important

Exact deletion timing is not guaranteed and may vary based on system load. To verify deletion, query the predictive optimization system table or run `DESCRIBE HISTORY` on the table. See [System tables](#system-tbls).

The buffer time between row expiration and permanent deletion can be up to 6 days plus the value of the data retention table property, which defaults to 7 days. For information on how to configure auto time-to-live to delete within a specific timeframe, see [Calculate configuration values for a target expiration period](#calculate) and [Configure data retention for time travel queries](<../history/_index.md>).

Auto time-to-live is available for Unity Catalog managed Delta Lake tables, Apache Iceberg tables, and Streaming tables with Lakeflow pipelines.

## Sections (read in order)

1. [Requirements + Turn on auto time-to-live](<01_Requirements_Turn_on_auto_time_to.md>)
2. [Data lifecycle](<02_Data_lifecycle.md>)
3. [Monitor auto time-to-live](<03_Monitor_auto_time_to_live.md>)
4. [Limitations](<04_Limitations.md>)
