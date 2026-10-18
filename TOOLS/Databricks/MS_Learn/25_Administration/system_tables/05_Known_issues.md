---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables/05_Known_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System tables reference - Known issues

[← Considerations for streaming system tables](<04_Considerations_for_streaming_syste.md>) · [overview ↑](<_index.md>) · section 5/5 of [System tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about Azure Databricks system tables for monitoring costs, auditing activity, tracking compute, and observing data and AI workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- New columns may be added to existing system tables at any time. Queries that rely on a fixed schema may break if new columns are introduced. Existing columns will not change or be removed. If you are writing system table data to another target table, consider [enabling schema evolution](<../../21_Tables/update_schema/_index.md>).
- New fields may be added to struct-typed columns at any time. If you are writing system table data to another target table, consider [enabling schema evolution](<../../21_Tables/update_schema/_index.md>).
- No support for real-time monitoring. Data is updated throughout the day. If you don't see a log for a recent event, check back later.
- The `__internal_logging` system table schema supports payload logging using [AI Gateway-enabled inference tables](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) for external models and provisioned throughput workloads. This schema is visible to account admins, but it cannot be enabled and should not be used for customer workflows.
- To prevent performance issues, system table queries that are not sufficiently selective return the following error: `System Table query returned too much data. Please repeat query with more selective predicates.`

- To enable system tables, you might need to grant network access to the system tables Blob storage endpoint. To view a list of every region's system tables' storage endpoint, see [Storage endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc).
- The system schemas `system.operational_data` and `system.lineage` are deprecated and will contain empty tables.
