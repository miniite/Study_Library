---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables_c4c93c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor costs using system tables

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides information about how to use the billable usage system table to monitor Databricks costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how you can use the `system.billing.usage` table on its own or joined with other system tables to get a picture of your account's Azure Databricks usage. The following feature-specific articles are also available:

- [Monitor serverless compute costs](<../serverless_billing/_index.md>)
- [Monitor job costs and performance](<../jobs_cost/_index.md>)
- [Monitor model serving costs](<../model_serving_cost.md>)

## Sections (read in order)

1. [How to read the usage table](<01_How_to_read_the_usage_table.md>)
2. [Sample queries](<02_Sample_queries.md>)
