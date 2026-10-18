---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_cost_budgets_faq"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/genie-cost-budgets-faq"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie cost and budgets FAQ

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie/genie-cost-budgets-faq)

<!-- explainer:start -->
> **From Microsoft Learn** - Frequently asked questions about Genie budgets, cost controls, usage, and how cost appears in the Azure Databricks billing system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/genie-cost-budgets-faq](https://learn.microsoft.com/en-us/azure/databricks/genie/genie-cost-budgets-faq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article answers common questions about Genie budgets, cost controls, usage, and how Genie cost appears in the Azure Databricks billing system tables. To set budgets and cost controls, see [Manage budgets and cost controls for Genie](<budgets/_index.md>). To query and analyze your usage and cost, see [Monitor and understand your Genie cost](<monitor_cost/_index.md>).

## When does the free monthly usage reset?

The free monthly usage resets on the first day of every month.

## How do I give each user $30 a month?

Create a budget scoped to Genie and set a **per-user threshold** of $30. The threshold applies to every user in the budget's scope, limiting each user's pay-as-you-go spend to $30 a month. Each user also keeps their free monthly usage, which the budget can't remove. To grant specific users or groups a higher limit, add a per-user or per-group override. See [Create and monitor budgets](<../25_Administration/budgets/_index.md>).

## What happens when a Genie budget is exhausted?

When a user reaches a budget limit, what happens depends on the action the admin set for the budget:

- **Alert**: An alert is sent to all the email addresses configured for the threshold that was met, and the user can keep using Genie products.
- **Block usage**: The user can't use Genie products until the budget resets or an admin raises their limit. The user sees a message that their budget is exhausted.

Users always keep their free monthly usage, which a budget can't remove. To give a blocked user more paid usage, an admin can raise their limit with a per-user or per-group override.

## When does the monthly budget limit reset?

Budget limits are tracked on a month-to-date basis and reset on the first day of every calendar month. When a threshold resets, users blocked by a **Block usage** action can use Genie products again, up to their limit.

## What happens if I don't block usage in my budget?

If you don't check **Block usage** for a threshold, Azure Databricks only sends alerts when the threshold is met. Users can continue using Genie products until another threshold that blocks usage, such as a per-user override, is met.

## If the shared threshold is exhausted, can a user keep spending until they reach their per-user threshold?

No. The shared threshold and per-user thresholds are evaluated independently, and a user is blocked by whichever limit with **Block usage** enabled is reached first. If the shared threshold is exhausted and set to block usage, every user in scope is blocked, even if they haven't reached their own per-user threshold or override. Likewise, a user who reaches their per-user threshold is blocked even if the shared pool still has budget remaining. The most permissive rule applies only among per-user thresholds and overrides, for example when a user belongs to multiple groups. It doesn't let a user spend past an exhausted shared threshold. See [Manage budgets and cost controls for Genie](<budgets/_index.md>).

## Which budget applies when more than one budget is scoped to Genie?

A user's effective limit is the **most permissive threshold within a budget, but the most restrictive limit across budgets**:

- **Within one budget**: If only one budget is scoped to Genie and a user belongs to one user group with a $100 threshold and another user group with a $200 threshold, the most permissive limit applies, so the user gets $200.
- **Across budgets**: If an admin creates more than one budget scoped to Genie, the most restrictive limit applies. For example, if a user's most permissive threshold is $100 in one budget and $200 in another, the user is blocked at $100.

## How do I monitor Genie spend?

Spend and usage data are available starting on July 8, 2026.

To review spending, use the following:

- **Budget details page**: View month-to-date spend, remaining budget, and per-user spend for budgets scoped to Unity Gateway. See [View budget details](<../25_Administration/budgets/03_View_budget_details.md#view-budget-details>).
- **Billable usage system table**: Query `system.billing.usage` for account-wide cost analysis. For example queries, see [Monitor and understand your Genie cost](<monitor_cost/_index.md>). For more about the system table, see [Billable usage system table reference](<../25_Administration/billing/_index.md>).

## Why doesn't per-user spend in the budget UI reconcile with the system tables?

The spend shown on the budget details page and in `system.billing.usage` can differ when compared at the same point in time. This is because the budget UI refreshes much more frequently than the system tables, which update every few hours. Given these latency differences, the figures are not expected to reconcile. Use the system tables as the source of truth for accurate usage.

## Why don't I see any free usage consumed before July 20, 2026?

Free usage visibility, under the `GENIE_FREE_USAGE` SKU, rolled out on July 20, 2026. Free usage consumed before that date is not backfilled.

## Does free usage factor in the 25% promotional discount?

The 25% promotional discount is applied directly to DBU metering, but only to billed usage. Free usage, which includes usage below the free allowance as well as Genie One and Genie Agents usage by users until January 31, 2027, is metered at the full rate. To estimate the equivalent cost of free usage if it were billed, factor in the 25% discount for the promotional period, as shown in [Estimate equivalent cost for free Genie usage](<monitor_cost/05_Estimate_equivalent_cost_for_free.md#estimate-equivalent-cost-for-free-genie-usage>). This is intended to give users the full 150 DBU per month allowance, whether or not the promotional period is active.
