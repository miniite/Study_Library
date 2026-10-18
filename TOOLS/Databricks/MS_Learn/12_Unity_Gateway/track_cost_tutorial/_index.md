---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/track_cost_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Track foundation model spend by user, team, or project

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Track foundation model spend with Unity Gateway: attribute cost by user across model services, then by team or project with service tags and request tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you analyze what's driving your foundation model spend with [Unity Gateway](<../../28_AI_governance/ai_gateway.md>). You attribute cost by user across the model services you govern, then add tags to track spend by team, project, or use case using system tables:

- [`system.billing.usage`](<../../25_Administration/billing/_index.md>): Azure Databricks consumption in Databricks units (DBUs) for Azure Databricks-provided models.
- [`system.billing.list_prices`](<../../25_Administration/pricing.md>): list prices to convert DBUs to dollars.
- [`system.ai_gateway.usage`](<../usage_tracking/_index.md>): request and token usage for every request.
- [`system.ai_gateway.external_model_spend`](<../cost_observability/02_External_models.md#external-models>): estimated cost in USD for external provider models.

## Sections (read in order)

1. [Prerequisites + Step 1: See which users are driving spend](<01_Prerequisites_Step_1_See_which_use.md>)
2. [Step 2: Set up usage and spend tracking by team or project](<02_Step_2_Set_up_usage_and_spend_trac.md>)
3. [Step 3: Analyze usage by team or project](<03_Step_3_Analyze_usage_by_team_or_pr.md>)
4. [Step 4: Analyze dollar spend by team or project](<04_Step_4_Analyze_dollar_spend_by_tea.md>)
5. [Step 5: Analyze cost per token by team or project](<05_Step_5_Analyze_cost_per_token_by_t.md>)
