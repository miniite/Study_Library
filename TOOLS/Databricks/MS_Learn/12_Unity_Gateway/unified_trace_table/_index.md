---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table

**Learn page, split into 8 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The unified trace table is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Unity Gateway is generally available, but its beta capabilities are enabled separately. An account admin must turn on the **Enhanced Unity Gateway** beta features from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

The unified trace table gives you a single place to monitor, debug, secure, and audit all activity across your Unity Gateway services.

A metastore admin sets up unified tracing once. After that, all Unity Gateway traffic is automatically logged with no per-endpoint setup.

Important

By default, only the metastore admin who creates the trace table can read it. No other users — including endpoint owners and security teams — can query the table until the owner explicitly grants access via Unity Catalog. See [Permissions and access control](#permissions).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [What is the unified trace table?](<02_What_is_the_unified_trace_table.md>)
3. [Unified trace table vs. inference tables](<03_Unified_trace_table_vs_inference_t.md>)
4. [Consume the unified trace table](<04_Consume_the_unified_trace_table.md>)
5. [Send client-side traces from your application](<05_Send_client_side_traces_from_your.md>)
6. [Trace Claude requests](<06_Trace_Claude_requests.md>)
7. [Permissions and access control](<07_Permissions_and_access_control.md>)
8. [Limitations](<08_Limitations.md>)
