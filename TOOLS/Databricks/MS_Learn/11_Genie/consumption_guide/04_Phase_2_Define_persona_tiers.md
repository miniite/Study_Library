---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/04_Phase_2_Define_persona_tiers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Phase 2: Define persona tiers

[← Phase 1: Run a discovery period](<03_Phase_1_Run_a_discovery_period.md>) · [Phase 3: Set budgets by persona →](<05_Phase_3_Set_budgets_by_persona.md>) · section 4/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the discovery period, group your users into tiers based on what you observed. Derive these tiers from real usage data rather than defining them up front: setting per-user and per-group limits before discovery means guessing at limits your users haven't shown you yet. Most organizations find a distribution similar to the following. Names vary, but the responsibilities are consistent.

| Persona | Description | Typical budget treatment |
| --- | --- | --- |
| **AI beginners** | Use Genie occasionally to boost productivity. Usage stays minimal, with occasional spikes. | Lowest per-user threshold. Many of these users stay within the free monthly allowance. |
| **AI practitioners** | Use Genie regularly. Use Genie One to deliver insights, or Genie Code to build and optimize data pipelines. | Moderate per-user threshold, set from observed median and 75th percentile consumption. |
| **AI power users** | Run long-running and asynchronous agentic tasks that drive significant organizational value. | Highest per-user threshold, applied as an override to the power-user group. |

Important

Set beginner thresholds high enough that users can grow into practitioners. A limit that blocks someone experimenting with Genie for the first time prevents their productivity.

### Size each tier from your own data

Use your discovery period data rather than fixed heuristics. Base your sizing on billed pay-as-you-go spend, which is what budgets track. Because the free monthly allowance is already excluded from billed spend, don't subtract it again.

1. **Establish your total baseline**: Query total billed Genie usage for your exact discovery-period date range from the billing system tables. See [Monitor and understand your Genie cost](<../monitor_cost/_index.md>).
2. **Segment your users by consumption**: Sort users by billed spend over the discovery period and identify your median, 75th percentile, and heaviest users. These become your beginner, practitioner, and power user tiers.
3. **Calculate per-tier totals**: Multiply your observed median and 75th percentile billed spend by the number of users in each tier.
4. **Add headroom for power users and growth**: Power user consumption varies too much to average. Add a multiplier to your ceiling to accommodate them, and apply a growth rate that reflects your expected adoption. Keep the total within what your organization has approved for AI spend.
5. **Create a user group per tier**: Create an account group for each persona, such as `genie-beginners`, `genie-practitioners`, and `genie-power-users`, and add users to the group matching their observed usage. Budgets apply thresholds to these groups in phase 3.

Note

You can ask Genie to help with this analysis. For the best results, make sure you have access to `system.billing.usage`, `system.access.assistant_events`, and `system.access.audit`.

### Consider an approval process for higher limits

Rather than raising limits reactively when users are blocked, define how a user requests a higher threshold. An application or ticketing process for power user access lets you grant high limits deliberately, in exchange for demonstrated value, and gives you a record of why each override exists.
