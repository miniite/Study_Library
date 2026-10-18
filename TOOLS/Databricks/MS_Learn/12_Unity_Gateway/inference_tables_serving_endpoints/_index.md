---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy)

**Learn page, split into 8 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

A new Unity Gateway experience is generally available. It is the enterprise control plane for governing LLM endpoints and coding agents with enhanced features. See [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>).

This article describes inference tables enabled by AI Gateway (legacy) for monitoring served models. The inference table automatically captures incoming requests and outgoing responses for an endpoint and logs them as a Unity Catalog Delta table. You can use the data in this table to monitor, evaluate, compare, and fine-tune machine learning models.

## Sections (read in order)

1. [What are inference tables enabled by AI Gateway (legacy)?](<01_What_are_inference_tables_enabled.md>)
2. [Requirements](<02_Requirements.md>)
3. [Enable and disable inference tables](<03_Enable_and_disable_inference_table.md>)
4. [Query and analyze results in the inference table](<04_Query_and_analyze_results_in_the_i.md>)
5. [Inference table schema for AI Gateway (legacy)](<05_Inference_table_schema_for_AI_Gate.md>)
6. [Agent inference table schemas](<06_Agent_inference_table_schemas.md>)
7. [Fast inference table for custom model serving endpoints](<07_Fast_inference_table_for_custom_mo.md>)
8. [Limitations](<08_Limitations.md>)
