---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor_cost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and understand your Genie cost

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost)

<!-- explainer:start -->
> **From Microsoft Learn** - Query and analyze Genie usage and cost in the Azure Databricks billing system tables, including how usage maps to SKUs and how promotional pricing appears.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie usage appears in the Azure Databricks billing system tables, where you can query and analyze your Genie costs and see how promotional pricing is reflected in your usage data. Each user, excluding service principals, receives 150 Databricks units (DBUs) per month free, and this article shows how to track consumption of that free allowance.

Note

Until January 31, 2027, Genie One and Genie Agents usage by users is free. Service principals are excluded, and their usage is billed. Genie Code remains billed beyond the per-user, per-month 150 DBU free allowance.

For information on setting budgets and cost controls for Genie, see [Manage budgets and cost controls for Genie](<../budgets/_index.md>).

## Sections (read in order)

1. [Query Genie usage from system tables](<01_Query_Genie_usage_from_system_tabl.md>)
2. [How Genie usage maps to SKUs](<02_How_Genie_usage_maps_to_SKUs.md>)
3. [Query Genie usage](<03_Query_Genie_usage.md>)
4. [Understand promotional pricing for Genie](<04_Understand_promotional_pricing_for.md>)
5. [Estimate equivalent cost for free Genie usage](<05_Estimate_equivalent_cost_for_free.md>)
