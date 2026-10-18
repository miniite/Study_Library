---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/03_Phase_1_Run_a_discovery_period"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Phase 1: Run a discovery period

[← Recommended approach](<02_Recommended_approach.md>) · [Phase 2: Define persona tiers →](<04_Phase_2_Define_persona_tiers.md>) · section 3/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The goal of the discovery period is to observe real usage, including spikes from your heaviest users, before you set individual limits.

### Choose a timeframe and scope

- **Timeframe**: 30 days is ideal, and 14 days is the practical minimum. Shorter periods rarely capture the full range of usage patterns.
- **Scope**: Pick a representative use case or team rather than enabling everyone at once. For example, start with a data engineering team using Genie Code.
- **Ceiling**: Set the ceiling high enough that your heaviest users don't hit it. If the ceiling blocks usage early, you learn what your limit is instead of what your users need.

Note

Genie One and Genie Agents usage by users is free through January 31, 2027. During this promotional period, that usage does not count toward the free monthly allowance or toward Genie usage tracked against a budget. A pilot on those products during the promotional period shows usage under the `GENIE_FREE_USAGE` SKU rather than the billed pay-as-you-go spend you use to size budgets. Use Genie Code usage to establish a cost baseline during this period, or estimate equivalent cost from your free-usage data in `system.billing.usage`.

### Configure a discovery budget

During discovery, use shared thresholds at the account or workspace level and don't set per-user thresholds yet.

1. Create a budget scoped to Genie. Use the **Unity Gateway** resource type and the `databricks-product: genie` resource tag. See [Create a budget for Genie](<../budgets/02_Create_a_budget_for_Genie.md#create-a-budget-for-genie>).
2. Set the scope to **All** workspaces for an account-wide view, or select specific workspaces to limit discovery to a pilot.
3. Add a shared threshold at the level of spend you want to observe up to, with only **Send alert** selected. Add lower alert-only thresholds, for example at 80%, so you get a warning as spend grows. A budget supports up to four shared thresholds.
4. Optionally, add a final shared threshold with **Block usage** selected as a hard backstop against runaway spend. Because you haven't set per-user limits yet, this backstop blocks every user in scope when the shared pool is exhausted, so set it high enough that your heaviest users don't hit it during discovery.

Note

Some organizations prefer a single, centralized account-level budget, while the majority prefer to manage budgets at the workspace level. If you set up both an account-level and a workspace-level budget, one does not override the other. Whichever limit is reached first sends alerts, blocks usage, or both, depending on your configuration.

Tip

During normal operation, alert on aggregate account and workspace spend and reserve blocking for individual user limits, so one user's spend can't interrupt everyone. Discovery is the exception: with no per-user limits in place yet, a shared blocking threshold is your only backstop, so keep it high.

### Watch usage as it develops

During the discovery period, monitor consumption to identify who your heaviest users are and what is driving their spend:

- Use the budget details page to watch estimated spend in near real time during the current month. See [View budget details](<../../25_Administration/budgets/03_View_budget_details.md#view-budget-details>). Because this page shows month-to-date spend that resets on the first of each month, use it for monitoring, not for sizing tiers across a discovery period that crosses a month boundary.
- Query `system.billing.usage` for per-user and per-product usage aggregated over your exact discovery-period date range. This is the reliable basis for sizing tiers. See [Monitor and understand your Genie cost](<../monitor_cost/_index.md>).
- Set alerts for teams you expect to be heavy users, so you learn about their consumption before they approach the ceiling.
