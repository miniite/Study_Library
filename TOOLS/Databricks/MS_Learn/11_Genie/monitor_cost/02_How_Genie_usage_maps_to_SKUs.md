---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor_cost/02_How_Genie_usage_maps_to_SKUs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and understand your Genie cost - How Genie usage maps to SKUs

[← Query Genie usage from system tables](<01_Query_Genie_usage_from_system_tabl.md>) · [Query Genie usage →](<03_Query_Genie_usage.md>) · section 2/5 of [Monitor and understand your Genie cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Query and analyze Genie usage and cost in the Azure Databricks billing system tables, including how usage maps to SKUs and how promotional pricing appears.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie usage is split across two SKUs based on whether the usage is free or billed, not based on the Genie product.

| SKU | What it contains | Billed? | Listed in `list_prices`? |
| --- | --- | --- | --- |
| Serverless Real-Time Inference (the exact SKU name varies by cloud and region) | All billed Genie usage | Yes | Yes |
| `GENIE_FREE_USAGE` | All free Genie usage. See [promotional pricing](#understand-promotional-pricing-for-genie) for what is free. | No | No |

Use `usage_metadata.genie.surface` to identify which product generated the usage: `GENIE_CODE`, `GENIE_ONE`, or `GENIE_AGENTS`.

### Billed usage: Serverless Real-Time Inference SKU

Genie usage that exceeds the free usage allowance is billed under the **Serverless Real-Time Inference** SKU, which is available on all clouds. The exact SKU name includes your cloud and region.

For example, the SKU name looks like `PREMIUM_SERVERLESS_REAL_TIME_INFERENCE_US_EAST`.

Because the Serverless Real-Time Inference SKU is shared with other product lines, always filter by `billing_origin_product = 'GENIE'` to isolate Genie usage.

### Free usage: GENIE\_FREE\_USAGE SKU

Note

The `GENIE_FREE_USAGE` SKU only starts appearing on July 20, 2026. Free usage consumed before this date is not visible in the system tables.

All free Genie usage appears under `sku_name = 'GENIE_FREE_USAGE'`. This includes:

- **Usage under the free allowance**: Each user, excluding service principals, has a free monthly allowance of 150 DBUs, which resets on the first of each month.
- **Genie One and Genie Agents promotional usage**: Until January 31, 2027, Genie One and Genie Agents usage by users is free, captured under the `GENIE_FREE_USAGE` SKU. Service principals are excluded, and their usage is billed.

This is a free usage SKU. It tracks consumption but does not carry a list price, so it has no corresponding entry in `system.billing.list_prices`. When you join `system.billing.usage` with `system.billing.list_prices`, rows with this SKU return no match. This is expected, because the usage is free.

To distinguish between products within the free usage SKU, filter on `usage_metadata.genie.surface`:

- `GENIE_CODE`: Genie Code free usage
- `GENIE_ONE`: Genie One
- `GENIE_AGENTS`: Genie Agents
