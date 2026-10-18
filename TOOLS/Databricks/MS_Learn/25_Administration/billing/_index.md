---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an overview of the billable usage system table, including the schema and example queries. With system tables, your account's billable usage data is centralized and routed to all regions, so you can view your account's global usage from whichever region your workspace is in.

For information on using this table to monitor costs and sample queries, see [Monitor costs using system tables](<../system_tables_c4c93c/_index.md>).

**Table path**: This system table is located at `system.billing.usage`.

## Sections (read in order)

1. [Record availability + Billable usage table schema](<01_Record_availability_Billable_usage.md>)
2. [Usage metadata reference](<02_Usage_metadata_reference.md>)
3. [Identity metadata reference](<03_Identity_metadata_reference.md>)
4. [Record type reference](<04_Record_type_reference.md>)
5. [Billing origin product reference](<05_Billing_origin_product_reference.md>)
6. [Product features reference](<06_Product_features_reference.md>)
