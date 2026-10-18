---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/migrate_to_unity_gateway"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to Unity Gateway

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway)

<!-- explainer:start -->
> **From Microsoft Learn** - Migrate legacy AI Gateway and model serving workloads to Unity Gateway, and route all AI traffic through Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway is the Azure Databricks control plane for enterprise AI. Built on Unity Catalog, it governs model services, external model providers, MCP servers, agents, skills, and tools from one place, with the same privileges, cost controls, guardrails, and observability you use for data. Legacy AI Gateway endpoints stay bound to a single workspace and don't provide this centralized governance.

Use this guide to move existing model serving and legacy AI Gateway workloads to Unity Gateway, and to turn on the **Enforce Unity Gateway** workspace setting so all generative AI traffic is governed through Unity Catalog.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Start fresh with Unity Gateway](<02_Start_fresh_with_Unity_Gateway.md>)
3. [Migrate existing workloads](<03_Migrate_existing_workloads.md>)
