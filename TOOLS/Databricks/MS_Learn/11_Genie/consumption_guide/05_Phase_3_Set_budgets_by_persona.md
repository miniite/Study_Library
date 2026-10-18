---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/05_Phase_3_Set_budgets_by_persona"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Phase 3: Set budgets by persona

[← Phase 2: Define persona tiers](<04_Phase_2_Define_persona_tiers.md>) · [Budget scope and Genie products →](<06_Budget_scope_and_Genie_products.md>) · section 5/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With tiers defined and user groups created, evolve your discovery budget into per-tier governance. Keep your account and workspace ceiling in place as a safety net.

A single budget can combine the following:

- **Shared threshold**: The aggregate pool for everyone in scope. Base this on your observed total usage plus your growth rate. Alert at 80% and block at 100%.
- **Per-user threshold**: The default individual limit, set from your beginner tier. This applies to every user in scope.
- **Per-user overrides**: Higher limits for your practitioner and power user groups.

For the configuration steps, see [Create a budget for Genie](<../budgets/02_Create_a_budget_for_Genie.md#create-a-budget-for-genie>).

Important

Shared thresholds and per-user thresholds are evaluated independently. Neither overrides the other, and a user is blocked as soon as the first threshold with **Block usage** enabled is reached. A per-user override raises an individual limit, not the shared pool. See [How shared and per-user thresholds work together](<../budgets/03_How_shared_and_per_user_thresholds.md#how-shared-and-per-user-thresholds-work-together>).

### Separate alerting from blocking

Shared thresholds and per-user thresholds handle alerting and blocking differently, so combine them deliberately:

- **On the shared threshold**, layer up to four thresholds to alert before you block. For example, set an alert-only threshold at 80% of the pool and a **Block usage** threshold at 100%. This warns admins as the aggregate pool fills, then stops spend at the ceiling.
- **On a per-user threshold**, actions are inherited across the default per-user threshold and all overrides. To enable both an alerting threshold and a blocking threshold, create two budgets, one alert-only and one block-only.
