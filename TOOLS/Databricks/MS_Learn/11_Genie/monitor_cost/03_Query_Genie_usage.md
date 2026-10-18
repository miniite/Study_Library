---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor_cost/03_Query_Genie_usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and understand your Genie cost - Query Genie usage

[← How Genie usage maps to SKUs](<02_How_Genie_usage_maps_to_SKUs.md>) · [Understand promotional pricing for Genie →](<04_Understand_promotional_pricing_for.md>) · section 3/5 of [Monitor and understand your Genie cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Query and analyze Genie usage and cost in the Azure Databricks billing system tables, including how usage maps to SKUs and how promotional pricing appears.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Query billed Genie usage and cost

The following query returns all billed Genie usage, per user and per day. This includes Genie Code and any other Genie usage metered under a priced SKU. It excludes rows under the free usage SKU (`GENIE_FREE_USAGE`).

```sql
SELECT
  u.account_id,
  u.workspace_id,
  u.usage_date,
  u.identity_metadata.run_as AS run_as_user,
  u.usage_metadata.genie.surface AS genie_surface,
  u.usage_metadata.genie.channel AS genie_channel,
  u.sku_name,
  SUM(u.usage_quantity) AS dbus,
  SUM(u.usage_quantity * lp.pricing.effective_list.default) AS list_cost
FROM system.billing.usage u
JOIN system.billing.list_prices lp
  ON  u.sku_name = lp.sku_name
  AND u.usage_end_time >= lp.price_start_time
  AND (lp.price_end_time IS NULL OR u.usage_end_time < lp.price_end_time)
WHERE u.billing_origin_product = 'GENIE'
  AND u.sku_name != 'GENIE_FREE_USAGE'
GROUP BY
  u.account_id,
  u.workspace_id,
  u.usage_date,
  u.identity_metadata.run_as,
  u.usage_metadata.genie.surface,
  u.usage_metadata.genie.channel,
  u.sku_name
ORDER BY u.usage_date DESC
```

### Query free and billed Genie usage per user

To see a monthly running total of per-user free versus billed Genie DBU consumption, use the following query.

Note

Free usage, under the `GENIE_FREE_USAGE` SKU, only starts appearing on July 20, 2026. Free usage consumed before this date is not visible in the system tables.

```sql
SELECT
  u.identity_metadata.run_as AS user,
  u.usage_metadata.genie.surface AS genie_surface,
  SUM(CASE WHEN u.sku_name = 'GENIE_FREE_USAGE' THEN u.usage_quantity ELSE 0 END) AS free_dbus,
  SUM(CASE WHEN u.sku_name != 'GENIE_FREE_USAGE' THEN u.usage_quantity ELSE 0 END) AS paid_dbus
FROM system.billing.usage u
WHERE u.billing_origin_product = 'GENIE'
  AND u.usage_date >= DATE_TRUNC('MONTH', CURRENT_DATE)
GROUP BY
  u.identity_metadata.run_as,
  u.usage_metadata.genie.surface
ORDER BY user, genie_surface
```

This helps you understand which users are consuming free usage (Genie Code free allowance, Genie One, and Genie Agents) versus billed Genie Code usage.
