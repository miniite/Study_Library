---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/cost_observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Unity Gateway cost

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability)

<!-- explainer:start -->
> **From Microsoft Learn** - Unity Gateway cost observability provides spend attribution, dashboard-based cost analysis, and SQL-based analysis using billing records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Observe and analyze cost for all Unity Gateway traffic by model service, target model, and requesting principal.

Account and workspace admins can view a consolidated overview of AI spend on the [AI page](<../../25_Administration/ai.md>) in Governance Hub.

Note

Cost observability is based on Azure Databricks billing records. For request-level usage analytics such as token counts, latency, requester details, and request tags, see [Track model usage](<../usage_tracking/_index.md>).

## Sections (read in order)

1. [Requirements + Attribution](<01_Requirements_Attribution.md>)
2. [External models](<02_External_models.md>)
3. [Observability](<03_Observability.md>)
4. [Analyzing cost](<04_Analyzing_cost.md>)
