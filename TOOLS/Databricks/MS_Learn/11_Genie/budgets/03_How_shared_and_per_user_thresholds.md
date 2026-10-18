---
id: "TOOLS/Databricks/MS_Learn/11_Genie/budgets/03_How_shared_and_per_user_thresholds"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage budgets and cost controls for Genie - How shared and per-user thresholds work together

[← Create a budget for Genie](<02_Create_a_budget_for_Genie.md>) · [Limitations →](<04_Limitations.md>) · section 3/4 of [Manage budgets and cost controls for Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Set budgets in Unity Gateway to monitor and control spending on Genie usage across users, groups, and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/budgets](https://learn.microsoft.com/en-us/azure/databricks/genie/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A single budget can combine a shared threshold and a per-user threshold (with per-user overrides). These two thresholds are evaluated independently. When a threshold has **Block usage** enabled, a user is blocked as soon as the first such threshold is reached:

- **Shared threshold**: A single pool of pay-as-you-go spend shared by everyone in the budget's scope. When the pool is exhausted, every user in scope is blocked, even if an individual user hasn't reached their per-user threshold.
- **Per-user threshold**: The default individual limit for each user in the budget's scope. When a user reaches this limit, that user is blocked, even if the shared pool still has budget remaining.
- **Per-user overrides**: A higher limit for specific users or groups. An override replaces the default per-user threshold for those users. It doesn't override the shared threshold.

A per-user override raises a user's individual limit, not the shared pool. A user can't spend past an exhausted shared threshold, and unused shared budget doesn't let a user spend past their own per-user limit. The **most permissive** rule applies only among per-user thresholds and overrides: when a user belongs to multiple groups with different overrides, they get the highest one. It doesn't apply between the shared threshold and per-user thresholds.

Using the preceding example configuration (a $5,000 shared threshold, a $100 per-user threshold, a $200 override for `genie-code`, and a $300 override for `power-users`, all with **Block usage** enabled):

- A user in `power-users` can spend up to $300 in pay-as-you-go usage, as long as the shared $5,000 pool isn't exhausted.
- If the shared $5,000 pool is exhausted, that user is blocked even if they haven't reached their own $300 limit.
- A user in both `genie-code` and `power-users` gets the more permissive $300 limit, not $200.

## Monitor and query Genie usage and cost

Monitor estimated Genie usage and cost on the budget details page, which refreshes frequently. See [View budget details](<../../25_Administration/budgets/03_View_budget_details.md#view-budget-details>).

To query and analyze Genie usage and cost across your account from the billing system tables, including how Genie usage maps to SKUs and how promotional pricing appears in your usage data, see [Monitor and understand your Genie cost](<../monitor_cost/_index.md>).
