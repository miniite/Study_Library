---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor_cost/01_Query_Genie_usage_from_system_tabl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and understand your Genie cost - Query Genie usage from system tables

[← overview](<_index.md>) · [How Genie usage maps to SKUs →](<02_How_Genie_usage_maps_to_SKUs.md>) · section 1/5 of [Monitor and understand your Genie cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Query and analyze Genie usage and cost in the Azure Databricks billing system tables, including how usage maps to SKUs and how promotional pricing appears.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To analyze Genie usage and cost, query the `system.billing.usage` table and join it with `system.billing.list_prices`. The `system.billing.usage` table updates every few hours and contains a row for each usage record.

The following columns are most relevant for understanding Genie cost:

| Column | Description |
| --- | --- |
| `billing_origin_product` | Set to `GENIE` for all Genie usage. |
| `sku_name` | The billing SKU. Varies by whether usage is free or billed. See [How Genie usage maps to SKUs](#how-genie-usage-maps-to-skus). |
| `usage_quantity` | The number of DBUs consumed. |
| `usage_metadata.genie.surface` | Identifies which Genie product generated the usage (`GENIE_CODE`, `GENIE_ONE`, or `GENIE_AGENTS`). |
| `usage_metadata.genie.channel` | The access channel, for example `UI`. |
| `identity_metadata.run_as` | The user whose identity was used to run the query. |
| `product_features.genie.offering_type` | The offering type, for example `PAYGO`. |
| `custom_tags` | Includes `{"databricks-product": "genie"}` for Genie usage. |
