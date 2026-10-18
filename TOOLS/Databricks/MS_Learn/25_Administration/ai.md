---
id: "TOOLS/Databricks/MS_Learn/25_Administration/ai"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governance-hub/ai"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI usage overview

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/governance-hub/ai)

<!-- explainer:start -->
> **From Microsoft Learn** - The AI page in Governance Hub shows AI usage and spend, including token usage, guardrail coverage, AI budgets, and recommendations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governance-hub/ai](https://learn.microsoft.com/en-us/azure/databricks/admin/governance-hub/ai); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can enable it from the account console **Previews** page. See [Manage Azure Databricks previews](<manage_previews.md>).

In Governance Hub, the **AI** page provides a centralized view of AI usage and spend across your Azure Databricks account. It summarizes token usage, how much of your AI traffic is governed, and which models and users are most active. Azure Databricks also surfaces recommendations to improve AI governance across the account.

![The AI page in Governance Hub, showing token usage, governed traffic, budgets, AI usage and spend, active models and users, and AI recommendations.](<../_media/governance_hub_ai_page_overview_262ce0_d1d3f2.png>)

The AI page includes the following tiles:

| Tile | Description |
| --- | --- |
| Token Usage | The total number of tokens used in scope. |
| Governed Traffic | The percentage of AI traffic covered by AI guardrails in scope. |
| Unity Gateway Budgets | The status of your AI budgets in scope. See [View and manage AI budgets](#budgets). |
| AI Usage | AI usage over time in scope. See [View AI usage](#ai-usage). |
| AI Spend | AI spend over time in scope. See [View AI spend](#ai-spend). |
| Active Models (30d) | The most active models over the last 30 days in scope. See [View active models](#active-models). |
| Active Users (30d) | The most active users over the last 30 days in scope. See [View active users](#active-users). |

The **AI recommendations** panel on the right suggests actions to improve AI governance across the account. See [Improve AI governance with recommendations](#ai-recommendations).

## Change the scope

In Governance Hub, the data displayed depends on the chosen *scope*, which you can select in the top right corner. For account admins, this is set to ![Globe icon.](<../_media/globeicon_ff1cf4_ee5522.svg>) **Account** by default. Select a different scope, such as an individual workspace, to update the dashboards to reflect that scope. For more information about who can view each scope, see [Access and permissions](<governance_hub.md#access-and-permissions>).

![The scope selector in the AI page of Governance Hub.](<../_media/governance_hub_ai_page_scope_d2181e_83bbcb.png>)

## View and manage AI budgets

The **Unity Gateway Budgets** tile tracks the status of the AI budgets in the chosen scope. You can click **Manage** to open the **Budgets** page. Azure Databricks automatically filters the results down to budgets where Unity Gateway is the resource type, and where the spending threshold has been exhausted.

![The Budgets page opened from the AI page of Governance Hub.](<../_media/governance_hub_ai_page_budgets_4e8d0d_cebd6d.png>)

- The **Shared status** column shows how much spend in the current month has exceeded the overall budget threshold.
- The **Per-user status** column shows how many users, if any, have exceeded the per-user threshold. It also reports how many users have been blocked from additional spending as a result. Click on the value to see details about per-user spend for this resource.

Click on a budget name to view additional details, or to edit it. Each budget page contains a summary of the threshold and spending over the last month. Click **Edit budget** to modify or add additional thresholds. To delete the budget, click the ![Down Caret](<../_media/down_caret_24da62_1374a9.png>) icon next to **Edit budget**, then click **Delete budget**.

![Details for a single budget when accessed from the AI page of Governance Hub.](<../_media/governance_hub_ai_page_budget_details_a8_ca8bf5.png>)

## View AI usage

The **AI Usage** tile tracks the number of model requests within the chosen scope over time. You can click **Review AI Usage** for details, which opens the **AI Usage** page.

This page contains a set of data visualizations and a list of models ordered by usage. By default, **Requests** is selected for the visualization. In the top right corner, you can modify this to display **Tokens** or **Spend**. In addition, data is grouped by **Models** over the last 30 days by default. You can modify these settings using the dropdowns in the top left corner.

![The AI Usage page in Governance Hub.](<../_media/governance_hub_ai_page_ai_usage_8d6110_111a35.png>)

Clicking on a specific model takes you to the Unity Gateway overview page for the model service. For more information, see [Track model usage](<../12_Unity_Gateway/usage_tracking/_index.md>).

## View AI spend

The **AI Spend** tile tracks AI spend in the chosen scope over time. You can click **Review AI Spend** for details, which opens the same **AI Usage** page covered in [View AI usage](#ai-usage). By default, **Spend** is selected for the visualization, and the data is grouped by **Model**.

![The AI Spend page in Governance Hub.](<../_media/governance_hub_ai_page_ai_spend_1ad914_826a7a.png>)

## View active models

The **Active Models (30d)** tile shows the most active models over the last 30 days as a horizontal bar graph. You can click **Review Model Families** for details, which opens the same page **AI Usage** page covered in [View AI usage](#ai-usage). By default, **Spend** is selected for the visualization, and the data is grouped by **Model Families**.

## View active users

The **Active Users (30d)** tile shows the most active users over the last 30 days as a horizontal bar graph. You can click **Review Active Users** for details, which opens the same page **AI Usage** page covered in [View AI usage](#ai-usage). By default, **Spend** is selected for the visualization, and the data is grouped by **Users**.

## Improve AI governance with recommendations

The AI recommendations panel suggests actions to improve AI governance across the account. Recommendations are read-only. They might include missing inference tables on high-volume models and missing fallbacks on high-volume models. Each recommendation lists the affected models. Click **Review** to see the full list of findings.

![The AI recommendations panel in Governance Hub.](<../_media/governance_hub_ai_page_ai_recommendation_df362b.png>)
