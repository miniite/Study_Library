---
id: "TOOLS/Databricks/MS_Learn/25_Administration/budgets/04_Known_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and monitor budgets - Known limitations

[← View budget details](<03_View_budget_details.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create and monitor budgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to set up and monitor budgets in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Budgets for Unity Gateway provide a near real-time estimate of the spend tracked against the configured thresholds, and actual costs incurred may differ from configured thresholds. This feature is intended to help with near real-time cost control. Do not use this feature as a way to ensure an absolute spend cap on final billed amounts. Azure Databricks is not responsible for costs incurred in excess of configured budget thresholds.

- You can configure a maximum of four alerts per budget. Each alert must have a unique monthly threshold value.
- Your account can have a maximum of 1,000 budgets.
- There could be up to a 24-hour delay between usage occurring and an email notification being sent. For [Unity Gateway budgets](<../../12_Unity_Gateway/budgets.md>), this delay is considerably shorter and near real-time.
- After you create a new budget, there could be a delay before you can see the budget details.
- Budgets do not factor in any billing credits or negotiated discounts your account might have. The spent amount is calculated by multiplying usage by the SKU list price.
- **Block usage thresholds are enforced approximately.** Enforcement uses a near-real-time estimate of cost, so actual spend may vary above or below the configured threshold. This means:

  - A user may be blocked before their actual spend reaches the threshold.
  - An amount of spend over the threshold may occur before enforcement takes effect. Active requests in progress when the threshold is reached are not interrupted.

  `system.billing.usage` remains the source of truth for actual billable usage. For discrepancies between usage tracked against a budget and actual costs, Azure Databricks may retroactively adjust budget estimates to reconcile them.
- Spend amounts in the budget alert emails, budget details page, and `system.billing.usage` may differ when compared at the same point in time. This is expected, because each source updates at a different rate:

  - **Budget alert emails**: Reflect spend at the moment the alert was triggered.
  - **Budget details page**: Updates frequently but may show a lower amount than a recent alert email when viewed shortly after.
  - **`system.billing.usage`**: Updates every few hours. Querying system tables shortly after receiving an alert may return a lower spend figure than the budget details page or alert emails.

  For [Unity Gateway](<../../12_Unity_Gateway/budgets.md>) and [Genie budgets](<../../11_Genie/budgets/_index.md>), enforcement (usage blocking and alert thresholds) is based on near real-time spend tracking and is not affected by system table refresh timing.
