---
id: "TOOLS/Databricks/MS_Learn/25_Administration/budgets/03_View_budget_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and monitor budgets - View budget details

[← What a Unity Gateway budget covers](<02_What_a_Unity_Gateway_budget_covers.md>) · [Known limitations →](<04_Known_limitations.md>) · section 3/4 of [Create and monitor budgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to set up and monitor budgets in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use email notifications to learn when monthly spending has surpassed your budget.

You can also track the status of a budget by clicking the budget name in the account console. The budget details page displays the current month's spend, the remaining budget, and a visualization of the day-to-day cumulative spend. Alert thresholds appear as dotted lines on the chart.

![Budget details](<../../_media/budgets_c4f421_875a1b.png>)

For budgets scoped to Unity Gateway, the budget details page also shows a per-user spend table. The table lists every user who has Unity Gateway usage within the budget scope, their month-to-date spend, and their status against the per-user threshold (under, approaching, or exceeded).

![Per-user spend table for a Unity Gateway budget](<../../_media/budgets_per_user_spend_478b3f_a130f2.png>)

## Update or delete a budget

To update or delete a budget, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the rightmost column of the budget's row and select **Edit budget** or **Delete budget**.

## Monitor serverless compute budgets

If your account uses serverless compute, you can use serverless usage policies to attribute your account's serverless usage. See [Attribute usage with serverless usage policies](<../budget_policies.md>).

For more information about serverless compute usage monitoring, see [Monitor the cost of serverless compute](<../serverless_billing/_index.md>).
