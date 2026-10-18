---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/08_Diagnose_a_cost_spike"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Diagnose a cost spike

[← Best practices for efficient Genie Code usage](<07_Best_practices_for_efficient_Genie.md>) · [overview ↑](<_index.md>) · section 8/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When Genie spend rises unexpectedly, budgets and system tables show you *when* it happened and *who* drove it, but not *why*. Find the cause before you change limits:

1. **Find where consumption is concentrated.** Query `system.billing.usage` to see which workspaces and users drove the increase, and over what dates. See [Monitor and understand your Genie cost](<../monitor_cost/_index.md>). To rank your top Genie Code users and their busiest tasks, use the Genie Code events dashboard. See [Measure Genie Code impact](<../impact.md>).
2. **Find out why.** For the users driving the spike, look at what they actually did instead of stopping at the totals:
   - Use the Genie Code events dashboard to see their heaviest chats and the kind of work behind them, such as building a dashboard, building a pipeline, or multi-asset editing.
   - Match what you see against the [common consumption drivers](#consumption-drivers): marathon chats, circling without convergence, and overly broad exploration.
   - For a specific expensive or off-track response, ask the user to click the bug icon at the end of the response, which copies the session ID, and send it to your account team. The session ID lets Azure Databricks trace what drove the consumption.
3. **Fix the specific cause.** Give the affected user the one practice that addresses what you found, rather than the whole list:
   - Marathon chats: start a new chat for each task.
   - Broad exploration or heavy asset reads: reference assets with `@` and write more precise prompts.
   - Repeated simple tasks on the default model: set the effort level to **Low**.
   - Missing guardrails: confirm workspace [instructions](<../instructions.md>) and [skills](<../skills/_index.md>) are in place. For the full set of practices, see [Best practices for efficient Genie Code usage](#efficient-genie-code-usage).
4. **Limit spend if needed.** If a user or group consistently exceeds what you approved, apply or lower a per-user override. See [Create a budget for Genie](<../budgets/02_Create_a_budget_for_Genie.md#create-a-budget-for-genie>).

## Educate your users

Budgets work best when users understand them. As part of your rollout, tell users the following:

- Genie usage is billed, and each user receives a free monthly allowance that resets on the first of each month.
- Task complexity affects consumption. Large agentic tasks consume more than short questions.
- What happens when they reach a limit, and how to request a higher one.

For answers to common questions, see [Genie cost and budgets FAQ](<../genie_cost_budgets_faq.md>).

## Limitations

Budgets provide a near real-time estimate of spend and are not an absolute spend cap. Review the full list of limitations before you rely on budgets for cost control. See [Limitations](<../budgets/04_Limitations.md#limitations>).

## Additional resources

- [Manage budgets and cost controls for Genie](<../budgets/_index.md>)
- [Monitor and understand your Genie cost](<../monitor_cost/_index.md>)
- [Genie cost and budgets FAQ](<../genie_cost_budgets_faq.md>)
- [Tips to improve Genie Code responses](<../tips.md>)
- [Measure Genie Code impact](<../impact.md>)
- [Create and monitor budgets](<../../25_Administration/budgets/_index.md>)
- [Analyze Unity Gateway cost](<../../12_Unity_Gateway/cost_observability/_index.md>)
- [Genie pricing](https://www.databricks.com/product/pricing/genie)
