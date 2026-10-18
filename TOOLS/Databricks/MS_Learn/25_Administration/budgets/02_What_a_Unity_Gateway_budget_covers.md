---
id: "TOOLS/Databricks/MS_Learn/25_Administration/budgets/02_What_a_Unity_Gateway_budget_covers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and monitor budgets - What a Unity Gateway budget covers

[← Requirements + Create a budget](<01_Requirements_Create_a_budget.md>) · [View budget details →](<03_View_budget_details.md>) · section 2/4 of [Create and monitor budgets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to set up and monitor budgets in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you scope a budget to the **Unity Gateway** product, the budget tracks all spend associated with [Unity Gateway](<../../28_AI_governance/ai_gateway.md>) endpoints defined in the scope. This currently covers [Pay-Per-Token](<../../12_Unity_Gateway/foundation_model_apis.md>) (also called PAYGO), [ai\_query](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query) (batch) inference, and optional external model usage through [model provider services](<../../12_Unity_Gateway/model_provider_services.md>).

Endpoint and Unity Catalog tags are respected. If you add a tag filter to the budget (for example, `team=ml-platform`), only Unity Gateway endpoints carrying that tag count toward the budget. Request tags don't affect budget matching.

Provisioned throughput inference requests are not currently tracked by Unity Gateway budgets.

For deeper cost analysis of Unity Gateway spend, including dashboards and usage details, see [Analyze Unity Gateway cost](<../../12_Unity_Gateway/cost_observability/_index.md>).

Account and workspace admins can view a summary of budget status and overall spend on the [Cost page](<../cost.md>) in Governance Hub.

For budgets that track Genie usage, see [Manage budgets and cost controls for Genie](<../../11_Genie/budgets/_index.md>).
