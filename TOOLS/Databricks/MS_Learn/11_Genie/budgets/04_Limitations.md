---
id: "TOOLS/Databricks/MS_Learn/11_Genie/budgets/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage budgets and cost controls for Genie - Limitations

[← How shared and per-user thresholds work together](<03_How_shared_and_per_user_thresholds.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage budgets and cost controls for Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Set budgets in Unity Gateway to monitor and control spending on Genie usage across users, groups, and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/budgets](https://learn.microsoft.com/en-us/azure/databricks/genie/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Budgets for Unity Gateway provide a near real-time estimate of the spend tracked against the configured thresholds, and actual costs incurred may differ from configured thresholds. This feature is intended to help with near real-time cost control. Do not use this feature as a way to ensure an absolute spend cap on final billed amounts. Azure Databricks is not responsible for costs incurred in excess of configured budget thresholds.

- Budgets cannot remove a user's free monthly usage.
- Each budget supports a maximum of four shared thresholds and 20 per-user overrides.
- Your account can have a maximum of 1,000 budgets.
- service principals do not receive free monthly usage and are billed for all of their usage.
- Budgets track LLM usage. Compute used to run queries, such as a SQL warehouse, is billed separately and is not included in Genie budgets.
- There can be a brief delay between usage occurring and an alert being sent.
- **Block usage thresholds are enforced approximately.** Enforcement uses a near-real-time estimate of cost, so actual spend may vary above or below the configured threshold. This means:

  - A user may be blocked before their actual spend reaches the threshold.
  - An amount of spend over the threshold may occur before enforcement takes effect. Active Genie requests in progress when the threshold is reached are not interrupted.

  `system.billing.usage` remains the source of truth for actual billable usage. For discrepancies between usage tracked against a budget and actual costs, Azure Databricks may retroactively adjust budget estimates to reconcile them.
- Spend amounts in the budget alert emails, budget details page, and `system.billing.usage` may differ when compared at the same point in time. This is expected, because each source updates at a different rate:

  - **Budget alert emails**: Reflect spend at the moment the alert was triggered.
  - **Budget details page**: Updates frequently but may show a lower amount than a recent alert email when viewed shortly after.
  - **`system.billing.usage`**: Updates every few hours. Querying system tables shortly after receiving an alert may return a lower spend figure than the budget details page or alert emails.

  Budget enforcement, including usage blocking and alert thresholds, is based on near real-time spend tracking and is not affected by system table refresh timing.

## Additional resources

- [Genie consumption guide](<../consumption_guide/_index.md>)
- [Create and monitor budgets](<../../25_Administration/budgets/_index.md>)
- [Manage budget permissions](<../../25_Administration/budget_permissions.md>)
- [Manage budgets for Unity Gateway](<../../12_Unity_Gateway/budgets.md>)
- [Analyze Unity Gateway cost](<../../12_Unity_Gateway/cost_observability/_index.md>)
- [Audit logs for AI/BI](<../../25_Administration/audit_logs_05dc40/_index.md>)
- [Genie cost and budgets FAQ](<../genie_cost_budgets_faq.md>)
