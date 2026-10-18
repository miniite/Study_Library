---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_mcp_service/03_Monitor_usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern an MCP - Monitor usage

[← Apply policies](<02_Apply_policies.md>) · [Network and client access →](<04_Network_and_client_access.md>) · section 3/4 of [Govern an MCP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Govern an MCP in Unity Catalog with tool selection, policies, network access, privileges, rate limits, and monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Usage:** View call volume, errors, and latency in the [usage dashboard](<../usage_tracking/02_Built_in_usage_dashboard.md#built-in-usage-dashboard>), or query `system.ai_gateway.usage` with `service_type = 'MCP_SERVICE'`.
- **Audit:** Review MCP changes and invocations (`mcpCall`) in `system.access.audit`. See [Audit logs](<../../25_Administration/audit_logs.md>).
- **Traces:** Inspect tool requests, responses, and policy decisions in the [unified trace table](<../unified_trace_table/_index.md>) after an admin enables it.

### Example: count calls by tool

```sql
SELECT mcp_metadata.tool_name AS tool_name, COUNT(*) AS calls
FROM system.ai_gateway.usage
WHERE service_type = 'MCP_SERVICE'
  AND service_name = 'system.ai.github'
GROUP BY mcp_metadata.tool_name
ORDER BY calls DESC;
```

For access to system tables, see [Monitor account activity with system tables](<../../25_Administration/system_tables/_index.md>).
