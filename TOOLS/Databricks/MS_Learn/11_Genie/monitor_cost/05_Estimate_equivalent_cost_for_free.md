---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor_cost/05_Estimate_equivalent_cost_for_free"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and understand your Genie cost - Estimate equivalent cost for free Genie usage

[← Understand promotional pricing for Genie](<04_Understand_promotional_pricing_for.md>) · [overview ↑](<_index.md>) · section 5/5 of [Monitor and understand your Genie cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Query and analyze Genie usage and cost in the Azure Databricks billing system tables, including how usage maps to SKUs and how promotional pricing appears.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost](https://learn.microsoft.com/en-us/azure/databricks/genie/monitor-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want to estimate what your free usage (Genie One, Genie Agents, or the Genie Code free allowance) would cost if it were billed at the Genie Code rate, you can resolve a proxy SKU from your workspace's existing billed Genie Code usage and apply that price.

How it works:

1. **Isolate free usage rows**: Filter `system.billing.usage` where `sku_name = 'GENIE_FREE_USAGE'`.
2. **Resolve a proxy regional SKU per workspace**: For each `workspace_id`, find the most recent record in `system.billing.usage` where `billing_origin_product = 'GENIE'` and `sku_name != 'GENIE_FREE_USAGE'`, scoped to the last 30 days to avoid a full history scan. Use that record's `sku_name` as the proxy.
3. **Attach the proxy SKU**: Join the free usage rows to the per-workspace proxy SKU lookup on `workspace_id`.
4. **Price lookup**: Join to `system.billing.list_prices` on the resolved `sku_name`, respecting the price validity window.

The following query returns the estimated cost of free usage, per user, for the current month.

```sql
-- Estimate the equivalent billed cost of GENIE_FREE_USAGE rows,
-- per user and workspace, with the 25% promotional discount applied.

WITH

-- Step 1: Isolate the free-usage rows for the current month
free_usage AS (
  SELECT
    account_id,
    workspace_id,
    identity_metadata.run_as AS run_as,
    usage_metadata.genie.surface AS genie_surface,
    usage_quantity,
    usage_end_time
  FROM system.billing.usage
  WHERE billing_origin_product = 'GENIE'
    AND sku_name = 'GENIE_FREE_USAGE'
    AND usage_date >= DATE_TRUNC('MONTH', CURRENT_DATE)
),

-- Step 2: Find the latest billed GENIE SKU per workspace, scoped to the last 30 days
latest_real_sku AS (
  SELECT
    workspace_id,
    max_by(sku_name, usage_start_time) AS proxy_sku_name
  FROM system.billing.usage
  WHERE billing_origin_product = 'GENIE'
    AND sku_name != 'GENIE_FREE_USAGE'
    AND usage_date >= CURRENT_DATE - 30
  GROUP BY workspace_id
),

-- Step 3: Attach the proxy SKU to each free-usage row
resolved AS (
  SELECT
    f.account_id,
    f.workspace_id,
    f.run_as,
    f.genie_surface,
    f.usage_quantity,
    f.usage_end_time,
    r.proxy_sku_name AS pricing_sku_name
  FROM free_usage f
  LEFT JOIN latest_real_sku r
    ON f.workspace_id = r.workspace_id
),

-- Step 4: Join to list prices on the resolved SKU + validity window, applying the 25% promotion
priced AS (
  SELECT
    r.account_id,
    r.workspace_id,
    r.run_as AS user,
    r.genie_surface,
    r.usage_quantity,
    lp.pricing.effective_list.default AS list_price_per_unit,
    r.usage_quantity * lp.pricing.effective_list.default * 0.75 AS estimated_list_cost
  FROM resolved r
  LEFT JOIN system.billing.list_prices lp
    ON  r.pricing_sku_name  = lp.sku_name
    AND r.usage_end_time    >= lp.price_start_time
    AND (lp.price_end_time IS NULL OR r.usage_end_time < lp.price_end_time)
)

-- Step 5: Aggregate per user, per workspace
SELECT
  account_id,
  workspace_id,
  user,
  genie_surface,
  SUM(usage_quantity) AS total_dbus,
  list_price_per_unit,
  SUM(estimated_list_cost) AS total_estimated_list_cost
FROM priced
GROUP BY account_id, workspace_id, user, genie_surface, list_price_per_unit
ORDER BY workspace_id, user, genie_surface
```

The `estimated_list_cost` column applies the 25% promotional discount, reflecting what this free usage would cost as billed usage during the promotional period (through January 31, 2027). See [Understand promotional pricing for Genie](#understand-promotional-pricing-for-genie).

Note

This query requires that at least one billed Genie Code usage record exists in the workspace. If a workspace has only free usage and no Genie Code usage, the proxy SKU is `NULL` and no price is resolved.

## Additional resources

- [Manage budgets and cost controls for Genie](<../budgets/_index.md>)
- [Genie consumption guide](<../consumption_guide/_index.md>)
- [Genie cost and budgets FAQ](<../genie_cost_budgets_faq.md>)
