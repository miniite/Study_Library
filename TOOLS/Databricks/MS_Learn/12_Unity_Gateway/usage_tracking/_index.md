---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/usage_tracking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model usage

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to monitor model usage for Unity Gateway services using the usage tracking system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to monitor usage for [Unity Gateway](<../../28_AI_governance/ai_gateway.md>) services using the usage tracking system table.

The usage tracking table captures request and response details for model services, model provider services, and MCP services. For model requests, it records metrics such as token usage and latency. For MCP requests, it records call and service metadata. Use the table to monitor users, track costs, and analyze service usage and performance.

Usage tracking also captures [`ai_query`](<../../13_Develop_agents/ai_query/_index.md>) requests to Databricks-provided model services.

Account and workspace admins can view a consolidated overview of AI usage on the [AI page](<../../25_Administration/ai.md>) in Governance Hub.

## Sections (read in order)

1. [Requirements + Query the usage table](<01_Requirements_Query_the_usage_table.md>)
2. [Built-in usage dashboard](<02_Built_in_usage_dashboard.md>)
3. [Usage table schema](<03_Usage_table_schema.md>)
4. [Nested column schemas](<04_Nested_column_schemas.md>)
5. [Tag requests for usage tracking](<05_Tag_requests_for_usage_tracking.md>)
