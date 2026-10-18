---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables_c4c93c/01_How_to_read_the_usage_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor costs using system tables - How to read the usage table

[← overview](<_index.md>) · [Sample queries →](<02_Sample_queries.md>) · section 1/2 of [Monitor costs using system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - This article provides information about how to use the billable usage system table to monitor Databricks costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users with permissions to access system table data can view and query their account's billing logs, located at `system.billing.usage`. Every billing record includes columns that attribute the usage amount to the specific resources, identities, and products involved.

- The `usage_metadata` column includes a struct with information about the resources or objects involved in the usage.
- The `identity_metadata` column includes information about the user or service principal that incurred the usage.
- The `custom_tags` column includes tags applied to the compute resource associated with the usage. This also includes tags added by serverless usage policies so you can attribute serverless usage.
- The `billing_origin_product` and `product_features` columns give you information about the exact product and features used.

For a complete reference of the usage table, see [Billable usage system table reference](<../billing/_index.md>).

## Operationalize billing data

Databricks recommends using [AI/BI dashboards](<../../16_Business_intelligence/dashboards.md>) to create cost monitoring dashboards using system table billing data. You can create a new dashboard, or account admins can import a pre-built, customizable cost monitoring dashboard. See [Usage dashboards](<../usage_533a61.md>).

You can also add alerts to your queries to help you stay informed about usage data. See [Create an alert](<../../09_Data_warehousing/create.md#create-alert>).
