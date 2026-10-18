---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/cost_observability/03_Observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Unity Gateway cost - Observability

[← External models](<02_External_models.md>) · [Analyzing cost →](<04_Analyzing_cost.md>) · section 3/4 of [Analyze Unity Gateway cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Unity Gateway cost observability provides spend attribution, dashboard-based cost analysis, and SQL-based analysis using billing records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The built-in usage dashboard includes a **Cost Analysis** page for monitoring cost and analyzing cost breakdowns over time. You can analyze cost across multiple dimensions, including:

- Model service
- Target model
- Requesting user or service principal

In addition to Azure Databricks cost, the dashboard includes external model spend from the `system.ai_gateway.external_model_spend` table.

To open the dashboard, click **Govern** in the top right of the Unity Gateway page, then click **Usage Dashboard**. For details on importing and updating the dashboard, see [Built-in usage dashboard](<../usage_tracking/02_Built_in_usage_dashboard.md#built-in-usage-dashboard>).

![ai-gateway cost analysis dashboard](<../../_media/cost_analysis_dashboard_36063c_d8c6fa.png>)



Note

Cost observability is available in dashboard version `0.4` and above. Account admins must update the dashboard to receive the latest template changes. See [Built-in usage dashboard](<../usage_tracking/02_Built_in_usage_dashboard.md#built-in-usage-dashboard>).
