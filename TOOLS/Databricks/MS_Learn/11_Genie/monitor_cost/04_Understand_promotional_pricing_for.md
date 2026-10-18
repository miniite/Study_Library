---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor_cost/04_Understand_promotional_pricing_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and understand your Genie cost - Understand promotional pricing for Genie

[← Query Genie usage](<03_Query_Genie_usage.md>) · [Estimate equivalent cost for free Genie usage →](<05_Estimate_equivalent_cost_for_free.md>) · section 4/5 of [Monitor and understand your Genie cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Query and analyze Genie usage and cost in the Azure Databricks billing system tables, including how usage maps to SKUs and how promotional pricing appears.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During the promotional period (through January 31, 2027), a 25% discount applies to all billed Genie usage. The discount is automatically factored into the DBU metering. To accurately calculate list cost, multiply the billed usage by `pricing.effective_list.default` from `system.billing.list_prices`. How the discount appears in your billing data depends on the Genie product.

### Genie Code promotional pricing

For Genie Code, the promotional pricing works as follows:

- **Free allowance**: Each user receives 150 free DBUs per month. This usage appears in `system.billing.usage` but is not billed.
- **Billed usage above the free allowance**: The 25% promotional discount is applied directly in the DBU metering, meaning the `usage_quantity` already reflects the discounted consumption. You can multiply directly by the list price to get your list cost, subject to your negotiated discount.

The discount is applied in DBU metering rather than as a separate discounted SKU, because the Serverless Real-Time Inference SKU is shared across multiple product lines. There is no separate discounted SKU for Genie.

The promotional discount is combined with applicable discounts on the Serverless Real-Time Inference SKU.

### Genie One and Genie Agents promotional pricing

Through January 31, 2027, Genie One and Genie Agents usage by users is free, and service principal usage is billed. Because free usage of these products uses the free usage SKU (`GENIE_FREE_USAGE`), no discount or DBU adjustment appears in the billing data for it. To estimate what this free usage would equal in billed usage, use the query in [Estimate equivalent cost for free Genie usage](#estimate-equivalent-cost-for-free-genie-usage), which includes the 25% discount in the `estimated_list_cost` column.
